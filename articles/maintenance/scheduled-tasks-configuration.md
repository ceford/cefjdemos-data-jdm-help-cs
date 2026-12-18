<!--
{
    "source": "https://docs.joomla.org/Help5.x:Scheduled_Tasks:_Options",
    "title": "Konfigurace pl\u00e1novan\u00fdch \u00faloh",
    "description": " ",
    "author": ""
}
-->

## Popis

Chcete-li nakonfigurovat plánované úlohy, vyberte na panelu nástrojů tlačítko Možnosti.

### Karta Konfigurovat úlohy

![nastavení časového limitu úlohy](../../../cs/images/maintenance/scheduled-tasks-configuration/01-configure-tasks-tab.png)

- **Časový limit úlohy** Výchozí hodnota je 300 sekund.

### Karta Líný plánovač

![nastavení líného plánování](../../../cs/images/maintenance/scheduled-tasks-configuration/02-lazy-scheduler-tab.png)

- **Povoleno** Úlohy jsou spouštěny návštěvníky webu.
- **Zakázáno** Úlohy se spouštějí externí cronovou úlohou.
- **Interval požadavků** Výchozí hodnota je 300 sekund.

### Karta Webový cron

![nastavení webového cronu](../../../cs/images/maintenance/scheduled-tasks-configuration/03-webcron-tab.png)

- **Webový cron** Ve výchozím nastavení je zakázán. Při povolení je ke spuštění úlohy vyžadován hash. Před prvním uložením se zobrazí zpráva, že je vyžadován klíč. Po uložení se zobrazí pole obsahující adresu URL odkazu Webcron, kterou lze zkopírovat.

*Přeloženo službou openai.com*