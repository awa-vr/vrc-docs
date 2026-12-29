---
# title: Tools
---

<script>
    const VPM_JSON_URL = "https://awa-vr.github.io/vrc-tools-vpm/index.json";
    const COPY_BUTTON_LABEL = "Copy URL";

    async function copyVPMToClipboard(button) {
        try {
            await navigator.clipboard.writeText(VPM_JSON_URL);
            if (button) {
                const previousLabel = button.textContent;
                button.textContent = "Copied";
                button.disabled = true;
                setTimeout(() => {
                    button.textContent = previousLabel || COPY_BUTTON_LABEL;
                    button.disabled = false;
                }, 1500);
            }
        } catch (error) {
            console.error("Failed to copy VPM repository URL:", error);
        }
    }
</script>

{{< hextra/hero-badge >}}
  <div class="hx:w-2 hx:h-2 hx:rounded-full hx:bg-primary-400"></div>
  <span>Free, open source</span>
  {{< icon name="arrow-circle-right" attributes="height=14" >}}
{{< /hextra/hero-badge >}}

<div class="hx:mt-6 hx:mb-6">
{{< hextra/hero-headline >}}
  Useful Unity tools&nbsp;<br class="hx:sm:block hx:hidden" />for VRChat avatar creation
{{< /hextra/hero-headline >}}
</div>

<div class="hx:mb-12">
{{< hextra/hero-subtitle >}}
  A collection of free and open-source tools made to make editing and making VRChat avatars faster and easier. All tools are licensed under [MIT](https://mit-license.org/) license.
{{< /hextra/hero-subtitle >}}
</div>

> [!NOTE] Adding to VCC
> <span>
>    <code>https://awa-vr.github.io/vrc-tools-vpm/index.json</code>
>    <button class="not-prose hx:font-medium hx:cursor-pointer hx:px-6 hx:py-3 hx:rounded-full hx:text-center hx:text-white hx:inline-block hx:bg-primary-600 hx:hover:bg-primary-700 hx:hextra-focus-visible hx:dark:bg-primary-600 hx:dark:hover:bg-primary-700 hx:transition-all hx:ease-in hx:duration-200" type="button" onclick="copyVPMToClipboard(this)">Copy URL</button>
>    <a href="vcc://vpm/addRepo?url=https://awa-vr.github.io/vrc-tools-vpm/index.json" class="not-prose hx:font-medium hx:cursor-pointer hx:px-6 hx:py-3 hx:rounded-full hx:text-center hx:text-white hx:inline-block hx:bg-primary-600 hx:hover:bg-primary-700 hx:hextra-focus-visible hx:dark:bg-primary-600 hx:dark:hover:bg-primary-700 hx:transition-all hx:ease-in hx:duration-200">Add to VCC</a>
> </span>

{{< cards cols="3" >}}
{{< card title="Animation Clip Organizer" link="animation-property-finder" image="/images/vpm-tools/animation-clip-organizer/clip-selector.png" subtitle="Adds cleaner UI for selecting animation clips in the Animation Clip Editor window." >}}
{{< card title="Animation Property Finder" link="animation-property-finder" image="/images/vpm-tools/animation-property-finder/window.png" subtitle="Quickly find what animation clips animate a given property on a GameObject." >}}
{{< card title="Controller Cleaner" link="controller-cleaner" image="/images/vpm-tools/controller-cleaner/window.png" subtitle="Clean up unneeded subassets from an animator controller." >}}
{{< card title="HierarchyPlus" link="hierarchyplus" image="/images/vpm-tools/hierarchy-plus/window.png" subtitle="Various tweaks for unity's Hierarchy panel." >}}
{{< card title="Parameter Renamer" link="parameter-renamer" image="/images/vpm-tools/parameter-renamer/window.png" subtitle="Quickly rename a parameter everywhere. (menus, parameters, controllers, contacts, etc.)" >}}
{{< card title="Preset Creator" link="preset-creator" image="/images/vpm-tools/preset-creator/window.png" subtitle="Quickly create, edit or remove presets for an avatar." >}}
{{< card title="Savable Presets" link="savable-presets" image="/images/vpm-tools/savable-presets/window.png" subtitle="Quickly creator or update an animator controller that can save presets in-game." >}}
{{< card title="VRC SDK+" link="vrc-sdkplus" image="/images/vpm-tools/vrc-sdkplus/menu.png" subtitle="A set of UI tweaks for the VRC SDK to make it faster to use." >}}
{{< card title="Sitting Fix" link="sitting-fix" image="" subtitle="Allows for FBT when in a VRC chair without gogoloco." >}}
{{< card title="Copy Cut Paste" link="copy-cut-paste" subtitle="Adds 3 buttons to the right-click menu." >}}
{{< card title="Core" link="core" subtitle="Core library that a lot of my tools rely on." >}}
{{< card title="NoAutoGame" link="noautogame" image="" subtitle="Automatically unfocuses the game window when going into play mode." >}}
<!-- {{< card title="" link="" image="" subtitle="" >}} -->
{{< /cards >}}

> [!TIP]
> Try [ALCOM](https://vrc-get.anatawa12.com/en/alcom/) for a faster and open-source alternative to [VRChat Creator Companion](https://vcc.docs.vrchat.com/).
>
> I'm not sponsored, it's just a great program.