<template>
  <div class="face-other">
    <div class="fields">
      <div class="face-title">{{ face.personName || t('memories', 'Unnamed person') }}</div>
      <p class="state">
        {{ t('memories', 'A face of the account of {user}, not one of yours.', { user: other.userName }) }}
      </p>

      <template v-if="other.canEdit">
        <p class="state">
          {{
            t(
              'memories',
              '{user} lets you correct it. What you save here changes the people of that account, for this face only.',
              { user: other.userName },
            )
          }}
        </p>
        <NcTextField
          ref="editField"
          class="field"
          v-model="editName"
          :label="t('memories', 'Name')"
          :label-visible="false"
          :placeholder="t('memories', 'Name')"
          @keypress.enter="saveName()"
        />
      </template>
      <p v-else-if="other.reason === 'read_only'" class="state">
        {{ t('memories', 'You cannot correct it, since you are not allowed to change this photo.') }}
      </p>
      <p v-else class="state">
        {{
          t(
            'memories',
            'You cannot correct it. {user} can allow that in the personal settings of Face Recognition, under "Shared photos".',
            { user: other.userName },
          )
        }}
      </p>
    </div>

    <NcNoteCard v-if="error" type="error">{{ error }}</NcNoteCard>

    <div class="actions">
      <NcButton @click="$emit('cancel')">
        {{ t('memories', 'Cancel') }}
      </NcButton>
      <NcButton v-if="other.canEdit && face.personName" :disabled="saving" @click="takeNameAway">
        {{ t('memories', 'Not this person') }}
      </NcButton>
      <NcButton v-if="other.canEdit" variant="primary" :disabled="!canSaveName" @click="saveName">
        {{ t('memories', 'Save') }}
      </NcButton>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, nextTick, ref, useTemplateRef, watch } from 'vue';

import NcButton from '@nextcloud/vue/components/NcButton';
import NcNoteCard from '@nextcloud/vue/components/NcNoteCard';
import NcTextField from '@nextcloud/vue/components/NcTextField';

import { t } from '@services/l10n';
import { faceRecognitionNameFaceOfOther, type IOtherAccount, type IOtherFace } from '@services/dav/face';

import { errorText, focusWithoutScrolling, inputOf } from './faceMarking';

/**
 * A face another account has on the photo: whose it is, and, when that
 * account allows it and the photo can be changed, who it is there. Only that
 * face is changed, never the person it was.
 */
defineOptions({
  name: 'FaceOtherPanel',
});

const props = defineProps<{
  face: IOtherFace;
  /** The account the face belongs to */
  other: IOtherAccount;
}>();

const emit = defineEmits<{
  /** Something was changed on the server; the text says what, for the user */
  done: [message: string];
  cancel: [];
}>();

const editField = useTemplateRef('editField');
const editName = ref('');
const saving = ref(false);
const error = ref('');

const target = computed(() => editName.value.trim());

const canSaveName = computed(
  () => props.other.canEdit && !saving.value && !!target.value && target.value !== (props.face.personName ?? ''),
);

watch(
  () => props.face.id,
  () => {
    editName.value = props.face.personName ?? '';
    error.value = '';
  },
  { immediate: true },
);

/** Puts the cursor in the name field, when there is one, without scrolling to it. */
function focusName() {
  nextTick(() => focusWithoutScrolling(() => inputOf(editField.value)));
}

async function saveName(): Promise<void> {
  if (!canSaveName.value) return;
  const name = target.value;
  await run(async () => {
    await faceRecognitionNameFaceOfOther(props.face.id, name);
    return t('memories', 'The face is "{name}" now, in the account of {user}.', { name, user: props.other.userName });
  });
}

async function takeNameAway(): Promise<void> {
  await run(async () => {
    await faceRecognitionNameFaceOfOther(props.face.id, '');
    return t('memories', 'The face has no name any more, in the account of {user}.', { user: props.other.userName });
  });
}

async function run(change: () => Promise<string>): Promise<void> {
  if (saving.value) return;
  saving.value = true;
  error.value = '';
  try {
    emit('done', await change());
  } catch (e) {
    console.error(e);
    error.value = errorText(e, t('memories', 'The name could not be saved.'));
  } finally {
    saving.value = false;
  }
}

defineExpose({ focusName });
</script>

<style lang="scss" scoped>
.face-other {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-top: 6px;
}

.fields {
  display: flex;
  flex-direction: column;
  gap: 8px;

  .face-title {
    font-weight: bold;
  }

  .state {
    margin: 0;
    font-size: 0.9em;
  }
}

.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: 8px;
}
</style>
