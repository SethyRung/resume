<script setup lang="ts">
import { useVueToPrint } from "vue-to-print";

interface InstallPromptEvent extends Event {
  prompt(): Promise<{ outcome: "accepted" | "dismissed" }>;
}

const sheetRef = useTemplateRef<HTMLElement>("sheet");
const workspaceRef = useTemplateRef<HTMLElement>("workspace");
const { width } = useElementSize(workspaceRef);
const previewScale = computed(() => Math.min(1, Math.max(0.1, width.value / 794)));

const templates = [
  { value: "modern", label: "Modern", component: resolveComponent("Modern") },
  { value: "classic", label: "Classic", component: resolveComponent("Classic") },
] as const;

const templateItems = [...templates];
const selectedId = useLocalStorage<(typeof templates)[number]["value"]>(
  "resume-studio:template",
  templates[0].value,
  {
    serializer: {
      read: (value) =>
        templates.find((template) => template.value === value)?.value ?? templates[0].value,
      write: (value) => value,
    },
  },
);
const activeTemplate = computed(
  () => templates.find((template) => template.value === selectedId.value) ?? templates[0],
);

const [DefineTemplatePicker, ReuseTemplatePicker] = createReusableTemplate();
const desktop = useMediaQuery("(min-width: 64rem)");
const drawerOpen = ref(false);
watch(desktop, () => {
  drawerOpen.value = false;
});

function focusDrawerClose(event: Event) {
  const drawer = event.target as HTMLElement;
  drawer.querySelector<HTMLButtonElement>('[data-slot="close"]')?.focus({ preventScroll: true });
}

function wrapDrawerTab(event: KeyboardEvent) {
  if (event.key !== "Tab" || event.altKey || event.ctrlKey || event.metaKey) return;

  const drawer = event.currentTarget as HTMLElement;
  const close = drawer.querySelector<HTMLButtonElement>('[data-slot="close"]');
  const radio = drawer.querySelector<HTMLButtonElement>('[role="radio"][tabindex="0"]');
  const [from, to] = event.shiftKey ? [close, radio] : [radio, close];
  // Reka's tabbable scan also counts links inside the inert thumbnails.
  if (event.target === from && to) {
    event.preventDefault();
    to.focus();
  }
}

const drawerContent = { onOpenAutoFocus: focusDrawerClose, onKeydown: wrapDrawerTab };

const standalone = useMediaQuery("(display-mode: standalone)");
const installed = ref(false);
const installHelpOpen = ref(false);
let installPrompt: InstallPromptEvent | undefined;

useEventListener(window, "beforeinstallprompt", (event) => {
  event.preventDefault();
  installPrompt = event as InstallPromptEvent;
});

useEventListener(window, "appinstalled", () => {
  installed.value = true;
  installPrompt = undefined;
});

async function installApp() {
  const prompt = installPrompt;
  if (!prompt) {
    installHelpOpen.value = true;
    return;
  }

  installPrompt = undefined;
  try {
    const { outcome } = await prompt.prompt();
    installed.value = outcome === "accepted";
  } catch {
    installHelpOpen.value = true;
  }
}

const { handlePrint } = useVueToPrint({
  content: sheetRef as any,
  removeAfterPrint: true,
  documentTitle: computed(() => `Sethy Rung — ${activeTemplate.value.label} Resume`),
});
</script>

<template>
  <UApp>
    <DefineTemplatePicker>
      <URadioGroup
        v-model="selectedId"
        :items="templateItems"
        variant="card"
        indicator="hidden"
        aria-label="Choose a resume template"
        :ui="{
          fieldset: 'grid grid-cols-2 gap-3',
          item: 'min-w-0 p-2 has-data-[state=checked]:border-primary has-data-[state=checked]:bg-primary-soft',
          wrapper: 'items-stretch gap-0 text-left',
          label: 'w-full cursor-pointer',
        }"
      >
        <template #label="{ item, modelValue }">
          <span
            class="flex aspect-[4/5] items-center justify-center overflow-hidden rounded-md bg-elevated"
            aria-hidden="true"
            inert
          >
            <span
              class="block aspect-[210/297] w-[210mm] shrink-0 zoom-[0.105] overflow-hidden shadow-thumbnail min-[360px]:zoom-[0.135] min-[1500px]:zoom-[0.17] sm:zoom-[0.16] lg:zoom-[0.13] xl:zoom-[0.155]"
            >
              <component :is="item.component" />
            </span>
          </span>
          <span
            class="flex items-center justify-between gap-1 px-1 pt-2 pb-0.5 text-sm font-semibold"
          >
            <span>{{ item.label }}</span>
            <UIcon
              :name="modelValue === item.value ? 'i-lucide-circle-check' : 'i-lucide-circle'"
              class="size-5 shrink-0"
              :class="modelValue === item.value ? 'text-primary' : 'text-muted'"
              aria-hidden="true"
            />
          </span>
        </template>
      </URadioGroup>
    </DefineTemplatePicker>

    <div class="min-h-dvh lg:grid lg:grid-cols-[minmax(0,1fr)_clamp(22rem,28vw,28rem)] print:block">
      <main
        ref="workspace"
        aria-label="Resume preview"
        class="min-w-0 px-3 pt-[calc(1rem+env(safe-area-inset-top))] pb-[calc(4.75rem+env(safe-area-inset-bottom))] sm:px-6 lg:pt-[calc(2rem+env(safe-area-inset-top))] lg:pb-8 print:p-0"
      >
        <div
          ref="sheet"
          class="print-area mx-auto w-[210mm] zoom-(--preview-scale) print:m-0 print:zoom-[1]"
          :style="{ '--preview-scale': previewScale }"
        >
          <component :is="activeTemplate.component" />
        </div>
      </main>

      <aside
        aria-label="Resume tools"
        class="contents lg:sticky lg:top-0 lg:flex lg:h-dvh lg:flex-col lg:border-s lg:border-default lg:bg-default print:hidden"
      >
        <div v-if="desktop" class="min-h-0 flex-1 overflow-y-auto p-5 xl:p-6">
          <h2 class="mb-5 text-xl font-semibold text-highlighted">Templates</h2>
          <ReuseTemplatePicker />
        </div>

        <div
          class="fixed inset-x-0 bottom-0 z-10 border-t border-default bg-default px-2 pt-2 pb-[calc(0.5rem+env(safe-area-inset-bottom))] sm:px-4 lg:static lg:px-5 lg:py-4 xl:px-6"
        >
          <div
            class="mx-auto flex max-w-md items-center justify-between gap-1 sm:justify-center sm:gap-3 lg:justify-end"
          >
            <UDrawer
              v-if="!desktop"
              v-model:open="drawerOpen"
              title="Templates"
              :close="{ 'aria-label': 'Close templates', class: 'size-11 justify-center' }"
              :content="drawerContent"
              :handle="false"
              :ui="{
                overlay: 'z-20 bg-inverted/35 print:hidden',
                content: 'z-20 max-h-[85dvh] rounded-t-2xl print:hidden',
                container:
                  'mx-auto max-w-lg px-4 pt-3 pb-[calc(1.25rem+env(safe-area-inset-bottom))]',
                title: 'text-xl',
              }"
            >
              <UButton
                icon="i-lucide-layout-grid"
                label="Templates"
                color="neutral"
                variant="ghost"
                class="min-h-11 gap-1.5 px-2 max-[359px]:text-xs"
              />
              <template #body>
                <ReuseTemplatePicker />
              </template>
            </UDrawer>

            <UButton
              v-if="!standalone && !installed"
              label="Install app"
              color="neutral"
              variant="ghost"
              class="min-h-11 px-2 max-[359px]:text-xs"
              @click="installApp"
            />
            <UButton
              icon="i-lucide-download"
              label="Download PDF"
              class="min-h-11 gap-1.5 px-2.5 max-[359px]:text-xs sm:px-3"
              @click="handlePrint"
            />
          </div>
        </div>

        <div v-if="desktop" class="px-5 pb-4 text-center xl:px-6">
          <UButton
            to="https://sethyrung.dev"
            label="sethyrung.dev"
            trailing-icon="i-lucide-arrow-up-right"
            color="neutral"
            variant="link"
            class="px-0 text-muted"
          />
        </div>
      </aside>
    </div>

    <UModal
      v-model:open="installHelpOpen"
      title="Install app"
      description="Use your browser’s install option to add Resume Studio to your device."
      :ui="{ overlay: 'z-30 bg-inverted/35 print:hidden', content: 'z-30 print:hidden' }"
    >
      <template #body>
        <ul class="list-disc space-y-2 ps-5 text-sm">
          <li>On iPhone or iPad, open Share and choose Add to Home Screen.</li>
          <li>In Safari on Mac, choose File, then Add to Dock.</li>
          <li>
            In other browsers, look for Install app or Add to Home screen in the browser menu.
          </li>
        </ul>
      </template>
    </UModal>
  </UApp>
</template>
