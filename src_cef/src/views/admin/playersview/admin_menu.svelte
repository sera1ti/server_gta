<script>
    import { translateText } from 'lang';
    import { slide, fade } from 'svelte/transition';
    import { executeClient } from 'api/rage';
    import './css/admin_main.sass';

    let adminCommands = [];

    export function updateAdminMenu(commands) {
        adminCommands = commands.map(command => ({
            name: translateText('admin', command),
            action: command
        }));
    }

    const selectCommand = (action) => {
        console.log(`Executing action: ${action}`);
        executeClient(`client:adminCommand`, action);
    }

    const onExit = () => {
        executeClient("client:OnCloseAdminMenu");
    }
</script>

<div id="admin-help">
    <div class="admin-help-card">
        <div class="nav">
            <div class="header">
                {translateText('admin', 'Админ Меню')} <div class="close" on:click={onExit}/>
            </div>
            <ul class="navigation">
                {#each adminCommands as command}
                    <li class="list" on:click={() => selectCommand(command.action)}>
                        <div class="title">
                            <span>{command.name}</span>
                        </div>
                    </li>
                {/each}
            </ul>
        </div>
    </div>
</div>