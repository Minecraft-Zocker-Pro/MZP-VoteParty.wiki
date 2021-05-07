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