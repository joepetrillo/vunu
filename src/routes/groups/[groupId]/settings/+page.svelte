<script lang="ts">
  import { enhance } from "$app/forms";
  import { resolve } from "$app/paths";

  import { ActionForm } from "#lib/action-form.svelte.ts";
  import ConfirmDialog from "#lib/components/ConfirmDialog.svelte";
  import Page from "#lib/components/Page.svelte";
  import { Button } from "#lib/components/ui/button/index.ts";
  import * as Field from "#lib/components/ui/field/index.ts";
  import { Input } from "#lib/components/ui/input/index.ts";
  import { GROUP_NAME_MAX, NICKNAME_MAX } from "#lib/group-fields.ts";

  import type { PageProps } from "./$types";

  let { data }: PageProps = $props();

  let group = $derived(data.group);
  let isOwner = $derived(group.me.role === "owner");
  // Members are ordered by when they joined, so this is who'd take over.
  let nextOwner = $derived(
    group.members.find((member) => member.userId !== group.me.userId)
  );

  // The page component is reused if the URL moves to another group, so tie
  // each form's pending action ID to this group.
  const scope = () => group.id;
  const nickname = new ActionForm({ scope });
  const rename = new ActionForm({ scope });
  const leave = new ActionForm({ scope });
  const deletion = new ActionForm({ scope });
  // Each button asks first; its dialog's confirm submits the form.
  let leaveForm = $state<HTMLFormElement>();
  let deleteForm = $state<HTMLFormElement>();
  let confirmingLeave = $state(false);
  let confirmingDelete = $state(false);
  let leaveConsequence = $derived(
    nextOwner === undefined
      ? "You're the last one in it, so the group will be deleted."
      : isOwner
        ? `${nextOwner.nickname} will become the owner. You can rejoin later with an invite.`
        : "You can rejoin later with an invite."
  );
</script>

<svelte:head>
  <title>Settings · {group.name} · Vunu</title>
</svelte:head>

<Page
  title="Settings"
  back={{
    href: resolve("/groups/[groupId]", { groupId: group.id }),
    label: group.name,
  }}
>
  <Field.Group>
    <form method="POST" action="?/nickname" {@attach enhance(nickname.submit)}>
      <Field.Field>
        <Field.Label for="nickname">Your name in this group</Field.Label>
        <!-- The button drops below once large text leaves the field too
             narrow to read. -->
        <div class="flex flex-wrap gap-3">
          <Input
            class="min-w-40 flex-1"
            id="nickname"
            name="nickname"
            value={group.me.nickname}
            required
            maxlength={NICKNAME_MAX}
            autocomplete="nickname"
          />
          <Button type="submit" variant="secondary" disabled={nickname.saving}>
            {nickname.saving ? "Saving…" : "Save"}
          </Button>
        </div>
        {#if nickname.error}
          <Field.Error>{nickname.error}</Field.Error>
        {/if}
      </Field.Field>
    </form>

    {#if isOwner}
      <form method="POST" action="?/rename" {@attach enhance(rename.submit)}>
        <Field.Field>
          <Field.Label for="group-name">Group name</Field.Label>
          <div class="flex flex-wrap gap-3">
            <Input
              class="min-w-40 flex-1"
              id="group-name"
              name="name"
              value={group.name}
              required
              maxlength={GROUP_NAME_MAX}
              autocomplete="off"
            />
            <Button type="submit" variant="secondary" disabled={rename.saving}>
              {rename.saving ? "Saving…" : "Rename"}
            </Button>
          </div>
          {#if rename.error}
            <Field.Error>{rename.error}</Field.Error>
          {/if}
        </Field.Field>
      </form>
    {/if}
  </Field.Group>

  <!-- Leaving and deleting sit apart from the everyday settings. -->
  <section class="mt-12" aria-labelledby="leave-heading">
    <h2 id="leave-heading" class="text-xl font-semibold">
      {isOwner ? "Leave or delete" : "Leave"}
    </h2>
    <p class="mt-1 mb-4 text-balance text-muted-foreground">
      {#if nextOwner === undefined}
        You're the only one here, so leaving deletes the group.
      {:else if isOwner}
        If you leave, {nextOwner.nickname} becomes the owner. Deleting removes
        the group for everyone.
      {:else}
        You can rejoin later with an invite.
      {/if}
    </p>
    <div class="flex flex-wrap gap-3">
      <form
        bind:this={leaveForm}
        method="POST"
        action="?/leave"
        {@attach enhance(leave.submit)}
      >
        <Button
          variant="outline"
          disabled={leave.saving}
          onclick={() => (confirmingLeave = true)}
        >
          {leave.saving ? "Leaving…" : "Leave group"}
        </Button>
      </form>
      {#if isOwner}
        <form
          bind:this={deleteForm}
          method="POST"
          action="?/delete"
          {@attach enhance(deletion.submit)}
        >
          <Button
            variant="destructive"
            disabled={deletion.saving}
            onclick={() => (confirmingDelete = true)}
          >
            {deletion.saving ? "Deleting…" : "Delete group"}
          </Button>
        </form>
      {/if}
    </div>
    <ConfirmDialog
      bind:open={confirmingLeave}
      title={`Leave ${group.name}?`}
      description={leaveConsequence}
      confirmLabel="Leave group"
      destructive={nextOwner === undefined}
      onconfirm={() => leaveForm?.requestSubmit()}
    />
    <ConfirmDialog
      bind:open={confirmingDelete}
      title={`Delete ${group.name}?`}
      description="It's removed for everyone, with its matches and watched list. This can't be undone."
      confirmLabel="Delete group"
      destructive
      onconfirm={() => deleteForm?.requestSubmit()}
    />
    {#if leave.error ?? deletion.error}
      <p class="mt-3 text-sm text-destructive" role="alert">
        {leave.error ?? deletion.error}
      </p>
    {/if}
  </section>
</Page>
