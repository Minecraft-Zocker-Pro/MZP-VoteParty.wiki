<h3>Configuration</h3>

    config:
      version: 0.0.1
      setup: true
    voteparty:
      setting:
        warn:
        - 1
        - 2
        - 3
        - 4
        - 5
        - 10
        - 25
        - 45
        - 60
        notify:
          chat: false
          actionbar: true
          sound: true
        player:
          min: 5
          bound: false
        vote:
          required: 100
        countdown: 5
        effect:
          firework:
            enabled: true
            start: 3
        announce:
          everyone: true
        reward:
          select:
            random: true
            default: 1
            group:
              vip:
                amount: 3
              vip2:
                amount: 6
          vote:
            enabled: true
            command:
            - give %player% DIAMOND_SWORD 1
      hook:
        discordsrv:
          announce:
            enabled: true
            vote:
              required: 95
            mention:
              enabled: true
            embed:
              enabled: true
              color: '#FFD700'
              avatar:
                name: MHF_CHEST
                uuid: 73d4e068-3a6d-4c8b-8f85-3323546955c4