Below is a list of valid placeholders for each field in the configuration file under the `messages` section.

1. messages
    1. error
        1. no_perms
            1. `#permission#` Displays the permission needed to access given command.
        1. player_offline
            1. `#player#` Displays the offline player that caused the command to cancel.
        1. player_missing
            1. '#player#' Displays the missing player that caused the command to cancel.
    1. command
        1. feed
            1. feeder_message
                1. `#feedee#` Displays the player who was fed.
            1. feedee_message
                1. `#feeder#` Displays the player who issued the command.
        1. gamemode
            1. invalid_gamemode
                1. `#gamemode#` Displays the invalid gamemode entered.
            1. gamemoder_message
                1. `#gamemodee#` Displays the player who's gamemode was changed.
                1.  `#gamemode#` Displays the gamemode the gamemodee was changed to.
            1. gamemodee_message
                1. `#gamemoder#` Displays the player who issued the command.
                1.  `#gamemode#` Displays the gamemode the gamemodee was changed to.
            1. gamemoded_message
                1. `#gamemode#` Displays the gamemode the player was changed to.
        1. heal
            1. healer_message
            1. healee_message
        1. identity
        1. nickname
            1. nicknamer_message
            1. nicknamee_message
            1. nicknamed_message
        1. uptime