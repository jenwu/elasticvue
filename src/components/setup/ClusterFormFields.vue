<template>
  <div class="q-mb-md">
    <div class="q-mb-md">
      <q-option-group v-model="cluster.auth.authType" inline :options="authorizationTypes" color="primary" />
    </div>

    <div class="q-mb-md">
      <custom-input
        v-model="cluster.name"
        :rules="[required]"
        :label="t('setup.test_and_connect.form.name.label')"
        autocomplete="off"
        outlined
        data-testid="cluster-edit-name"
        autofocus
      />
    </div>

    <div v-if="cluster.auth.authType === AuthType.basicAuth || cluster.auth.authType === AuthType.apiKey" class="row q-mb-md">
      <div v-if="cluster.auth.authType === AuthType.basicAuth" class="col q-pr-md">
        <custom-input
          v-model="cluster.auth.authData.username"
          outlined
          :rules="[required]"
          :label="t('setup.test_and_connect.form.username.label')"
          autocomplete="off"
        />
      </div>

      <div v-if="cluster.auth.authType === AuthType.basicAuth" class="col">
        <custom-input
          v-model="cluster.auth.authData.password"
          autocomplete="off"
          outlined
          :rules="[required]"
          :label="t('setup.test_and_connect.form.password.label')"
          :type="passwordVisible ? 'text' : 'password'"
        >
          <template #append>
            <q-icon
              :name="passwordVisible ? 'visibility' : 'visibility_off'"
              class="cursor-pointer"
              @click="passwordVisible = !passwordVisible"
            />
          </template>
        </custom-input>
      </div>

      <div v-if="cluster.auth.authType === AuthType.apiKey" class="col">
        <custom-input
          v-model="cluster.auth.authData.apiKey"
          autocomplete="off"
          outlined
          :rules="[required]"
          :label="t('setup.test_and_connect.form.api_key.label')"
          :type="passwordVisible ? 'text' : 'password'"
        >
          <template #append>
            <q-icon
              :name="passwordVisible ? 'visibility' : 'visibility_off'"
              class="cursor-pointer"
              @click="passwordVisible = !passwordVisible"
            />
          </template>
        </custom-input>
      </div>
    </div>

    <div v-if="cluster.auth.authType === AuthType.awsIAM">
      <custom-input
        v-model="cluster.auth.authData.accessKeyId"
        autocomplete="off"
        outlined
        :rules="[required]"
        :label="t('setup.test_and_connect.form.access_key_id.label')"
        class="q-mb-md"
      />
      <custom-input
        v-model="cluster.auth.authData.secretAccessKey"
        autocomplete="off"
        outlined
        :rules="[required]"
        :label="t('setup.test_and_connect.form.secret_access_key.label')"
        class="q-mb-md"
      />
      <custom-input
        v-model="cluster.auth.authData.region"
        autocomplete="off"
        outlined
        :rules="[required]"
        :label="t('setup.test_and_connect.form.region.label')"
        class="q-mb-md"
      />
      <custom-input
        v-model="cluster.auth.authData.sessionToken"
        autocomplete="off"
        outlined
        :label="t('setup.test_and_connect.form.session_token.label')"
        class="q-mb-md"
      />
    </div>

    <custom-input
      v-model="cluster.uri"
      name="uri"
      :rules="[validateUri, required]"
      outlined
      :label="t('setup.test_and_connect.form.uri.label')"
    >
      <template #append>
        <q-icon name="close" class="cursor-pointer" @click="resetUri" />
      </template>
    </custom-input>
    <div v-if="buildConfig.hints.ssl" :class="{ 'text-muted': !ssl, 'text-bold': ssl }">
      {{ t('shared.ssl_hint.hint') }}
      <a
        aria-label="SSL Configuration help"
        href="https://github.com/cars10/elasticvue/wiki/Access-clusters-using-SSL"
        rel="nofollow"
        target="_blank"
        class="q-ml-sm"
      >
        {{ t('shared.ssl_hint.help') }}
      </a>
    </div>

    <v-col cols="12" sm="6">
      <v-menu
        v-model="colorPickerMenu"
        :close-on-content-click="false"
        location="bottom"
      >
        <template v-slot:activator="{ props }">
          <v-text-field
            v-model="cluster.customColor"
            :label="$t('cluster.form.custom_color')"
            :rules="colorRules"
            variant="outlined"
            density="comfortable"
            readonly
            v-bind="props"
            :prepend-inner-icon="mdi-palette"
            :hint="$t('cluster.form.custom_color_hint')"
            persistent-hint
          >
            <template v-slot:append-inner>
              <div
                class="color-preview"
                :style="{ backgroundColor: cluster.customColor || '#1976d2' }"
              />
            </template>
          </v-text-field>
        </template>

        <v-card>
          <v-card-text>
            <v-color-picker
              v-model="cluster.customColor"
              mode="hex"
              :swatches="colorSwatches"
              show-swatches
              hide-canvas
              hide-sliders
              hide-inputs
            />
          </v-card-text>
          <v-card-actions>
            <v-spacer />
            <v-btn
              variant="text"
              @click="resetColor"
            >
              {{ $t('common.reset') }}
            </v-btn>
            <v-btn
              variant="text"
              color="primary"
              @click="colorPickerMenu = false"
            >
              {{ $t('common.done') }}
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-menu>
    </v-col>
  </div>
</template>

<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { useTranslation } from '../../composables/i18n.ts'
import { DEFAULT_CLUSTER_URI } from '../../consts.ts'
import { AuthType, ElasticsearchClusterConnection } from '../../store/connection.ts'
import { buildConfig } from '../../buildConfig.ts'
import CustomInput from '../shared/CustomInput.vue'

const props = defineProps<{ modelValue: ElasticsearchClusterConnection }>()

const authorizationTypes = [
  { value: AuthType.none, label: 'No authorization' },
  { value: AuthType.basicAuth, label: 'Basic auth' },
  { value: AuthType.apiKey, label: 'API key' },
  { value: AuthType.awsIAM, label: 'AWS IAM' }
]

const cluster = ref(props.modelValue)

const passwordVisible = ref(false)
const t = useTranslation()
const validateUri = (uri: string) => {
  try {
    new URL(uri)
    if (/^https?:\/\/.*/.test(uri)) {
      return true
    }
  } catch (_e) {
    return 'Invalid uri'
  }
  return false
}

const required = (val: string) => !!val || 'required'

const resetUri = () => (cluster.value.uri = DEFAULT_CLUSTER_URI)
const ssl = computed(() => /^https/.test(cluster.value.uri))

const emit = defineEmits(['update:modelValue', 'update:formValid'])
watch(cluster, (value) => emit('update:modelValue', value))

const colorPickerMenu = ref(false)
const colorSwatches = [
  ['#1976d2', '#2196f3', '#03dac6', '#4caf50'],
  ['#ff9800', '#ff5722', '#f44336', '#e91e63'],
  ['#9c27b0', '#673ab7', '#3f51b5', '#009688'],
  ['#795548', '#607d8b', '#424242', '#000000']
]

const colorRules = computed(() => {
  return [
    v => !v || /^#([A-Fa-f0-9]{6}|[A-Fa-f0-9]{3})$/.test(v) || t('cluster.form.invalid_color_format')
  ]
})

const resetColor = () => {
  cluster.value.customColor = '#1976d2'
}
</script>

<style scoped>
.color-preview {
  width: 24px;
  height: 24px;
  border-radius: 4px;
  border: 1px solid rgba(0, 0, 0, 0.12);
  cursor: pointer;
}
</style>
