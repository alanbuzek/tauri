<script>
import { TrayIcon } from "@tauri-apps/api/tray";
import { Menu } from "@tauri-apps/api/menu";

const { onMessage } = $props();

const icon = $state(null);
const tooltip = $state(null);
const title = $state(null);
const iconAsTemplate = $state(false);
const menuOnLeftClick = $state(true);
const menuItems = $state([]);

function onItemClick(detail) {
  onMessage(`Item ${detail.text} clicked`);
}

async function create() {
  TrayIcon.new({
    icon,
    tooltip,
    title,
    iconAsTemplate,
    menuOnLeftClick,
    menu: await Menu.new({
      items: menuItems.map((i) => i.item),
    }),
    action: (event) => onMessage(event),
  }).catch(onMessage);
}
</script>

<div class="flex flex-col children:grow gap-2">
  <div class="flex gap-1">
    <input
      class="input grow"
      type="text"
      placeholder="Title"
      bind:value={title}
    />

    <input
      class="input grow"
      type="text"
      placeholder="Tooltip"
      bind:value={tooltip}
    />

    <label>
      <input type="checkbox" class="checkbox" bind:checked={menuOnLeftClick} />
      Menu on left click
    </label>
  </div>

  <div class="flex gap-1">
    <input
      class="input grow"
      type="text"
      placeholder="Icon path"
      bind:value={icon}
    />

    <label>
      <input type="checkbox" class="checkbox" bind:checked={iconAsTemplate} />
      Icon as template
    </label>
  </div>

  <div class="flex children:grow">
    <MenuBuilder bind:items={menuItems} itemClick={onItemClick} />
  </div>

  <div class="flex">
    <button class="btn" onclick={create} title="Creates the tray icon"
      >Create tray</button
    >
  </div>
</div>
