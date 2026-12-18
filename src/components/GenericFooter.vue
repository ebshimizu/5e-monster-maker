<template>
  <div class="generic-footer q-py-xs text-center text-body1">
    <span class="ogl-link" @click.stop="oglDialog = true">{{
      $t('app.ogl')
    }}</span>
    |
    <span class="privacy" @click.stop="privacyDialog = true">{{
      $t('app.privacy')
    }}</span>
    |
    <span class="version" @click="changelog = true"
      >v{{ majorVersion }}.{{ minorVersion }}.{{ revision }} build
      {{ buildNumber }}</span
    >
    | Created by <strong>Falindrith</strong> |
    <q-btn
      round
      icon="fa-brands fa-bluesky"
      class="q-mx-1"
      @click="openLink('https://bsky.app/profile/falindrith.me')"
    >
      <q-tooltip class="text-body2">Bluesky: @falindrith.me</q-tooltip>
    </q-btn>
    <q-btn
      round
      icon="fa-brands fa-telegram"
      class="q-mx-1"
      @click="openLink('https://t.me/falindrith')"
    >
      <q-tooltip class="text-body2">Telegram: @falindrith</q-tooltip>
    </q-btn>
    <q-btn
      round
      icon="mdi-email-outline"
      class="q-mx-1"
      @click="openLink('mailto:falindrith_dev@proton.me')"
    >
      <q-tooltip class="text-body2">Send an Email</q-tooltip>
    </q-btn>
    <q-btn
      round
      icon="mdi-github"
      class="q-mr-1"
      @click="openLink('https://github.com/ebshimizu/5e-monster-maker')"
    >
      <q-tooltip class="text-body2">Source Code</q-tooltip>
    </q-btn>
    <q-btn round @click="openLink('https://ko-fi.com/E1E2KHZ3')"
      ><q-tooltip class="text-body2">Tip Jar</q-tooltip
      ><q-avatar size="36px"><img src="../assets/ko-fi-icon.png" /></q-avatar
    ></q-btn>
  </div>
  <q-dialog v-model="oglDialog">
    <q-card>
      <q-card-section>
        <div class="text-h6">{{ $t('editor.ogl') }}</div>
      </q-card-section>

      <q-separator />

      <q-card-section style="max-height: 50vh" class="scroll" v-html="oglText">
      </q-card-section>

      <q-separator />

      <q-card-actions align="right">
        <q-btn v-close-popup flat label="Done" color="primary" />
      </q-card-actions>
    </q-card>
  </q-dialog>
  <q-dialog v-model="changelog" full-height>
    <q-card style="width: 100%; max-width: 75vw">
      <q-card-section>
        <div class="text-h6">{{ $t('changelog') }}</div>
      </q-card-section>
      <q-separator />
      <q-card-section class="scroll">
        <changelog-content />
      </q-card-section>
      <q-separator />
      <q-card-actions align="right">
        <q-btn v-close-popup flat label="Close" color="primary" />
      </q-card-actions>
    </q-card>
  </q-dialog>
  <q-dialog v-model="privacyDialog">
    <q-card>
      <q-card-section><div class="text-h6">Privacy Note</div></q-card-section>
      <q-separator />
      <q-card-section>
        <div class="text-body2">
          None of the data on this page ever leaves your browser, unless you
          export it with the provided export tools. Additionally, no AI is being
          trained on monster data input in to this site. Your creations are
          yours, and yours alone.
        </div>
        <br />
        <div class="text-body2">
          Additionally, this page collects no data about you, except for data
          that Github Pages (our hosting provider) almost certainly logs. There
          are no trackers on this page, no analytics to worry about. However,
          this means that I actually don't know how many people are using the
          site, so if you like it (or not!), send me a note!
        </div>
        <br />
        <div class="text-body2">
          I have no intent to change any of this as long my name is in the title
          of the app.
        </div>
        <br />
        <div class="text-body2">- Falindrith</div>
      </q-card-section>
    </q-card>
  </q-dialog>
</template>

<script lang="ts">
import { defineComponent, ref } from 'vue'
import { useAppVersion } from './useAppVersion'
import ogl from '../data/OGL.txt?raw'
import ChangelogContent from './ChangelogContent.vue'
import { useEditorStore } from 'src/stores/editor-store'

// TODO: don't forget to change the target changelog when the app has an update
// that should trigger a notice
const TARGET_CHANGELOG = 'v2.4.0'

export default defineComponent({
  name: 'GenericFooter',
  components: { ChangelogContent },
  setup() {
    const appVersion = useAppVersion()
    const editorStore = useEditorStore()

    const changelog = ref(false)
    if (editorStore.changelogShown !== TARGET_CHANGELOG) {
      changelog.value = true
      // show once
      editorStore.changelogShown = TARGET_CHANGELOG
    }

    return {
      openLink: (url: string) => window.open(url),
      oglDialog: ref(false),
      privacyDialog: ref(false),
      changelog,
      oglText: ogl.replace(/\n/g, '<br />'),
      ...appVersion,
    }
  },
})
</script>

<style lang="scss" scoped>
.ogl-link,
.privacy,
.version {
  color: #03a9f4;
  cursor: pointer;
}

.ogl-link:hover,
.version:hover {
  color: #81d4fa;
}
</style>
