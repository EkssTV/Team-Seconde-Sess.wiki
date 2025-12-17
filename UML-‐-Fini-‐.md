<img width="2048" height="1356" alt="ZLTBRzms4BuBq7yWSaXanElU3JH8u6uUG9CwjNqg0fgLk5h64YcBrDfEcl_U6LAKI3qMFZXMlXdEVFCa_LORrfgkhjB425DnihtykBqWNs-sLzTaGsu-_qboLJSLDscI9g_8PhCXboo_OoNNv3VoMHLT1Ly0fqdZSFAYP3K_OordByZFD24ahvZMv0A0T_3ZC0BMAHK5buQS4stQ4PHmFC" src="https://github.com/user-attachments/assets/918e10c8-4b2f-402f-8363-2164648a418a" />


> Voici son code PlantUML 
> (Il n'a pas été fait avec l'IA) 
> [URL PLANTUML](https://editor.plantuml.com/uml/ZLTBRzms4BuBq7yWSaXanElU3JH8u6uUG9CwjNqg0fgLk5h64YcBrDfEcl_U6LAKI3qMFZXMlXdEVFCa_LORrfgkhjB425DnihtykBqWNs-sLzTaGsu-_qboLJSLDscI9g_8PhCXboo_OoNNv3VoMHLT1Ly0fqdZSFAYP3K_OordByZFD24ahvZMv0A0T_3ZC0BMAHK5buQS4stQ4PHmFCHUaqfeGsMJ0ugV7fQSjHJzJ70ja34jkCudTfGi5s1HP2SnWXH2xDSOnYTvO9KeC9BjOyuR8vGSfSY6whmLWClIXugUMK5pVR1qhUL2vAOtdIRsdpX_46wKlYyG_i-HyPnlZ62KbeMIqs2_TbptE6RjdszUH2deKReIE10w6Xd8dnMO-lSxpysiDVwoSDmSdY6G-HRqXwgNOesnpeXA6BvOw8bDI9-gZrVRaLkejmlcQ5wSoZGr2ubfAlR4soWnbnOAapAlj927IV_lEQlC7a0X1oplsXPcpOzBSDvBN0onJBC3fmspnWAO5GK5jvaeCBfpa9mC9xgcMPFXCSSjgxjyVmxqudDhmbe13JivaZ_OZyXklcUov7q0LiLzHahJaRPEz-h1aftY47Ps4bOomoH4zfQ7PQNdoqv4TVq0u8URJsDXMwKmzTTt7b2TQJf3VoY9vRxcZyPBX0m4MsdQfr6oKtJNkWvvZx-zf10QkulUTxpZasxfPPa17nZXAJ6YvjGeYkc9wk3Dx5IRy-70M5yfQcRWA0Z6z45n2jZ6S8tKy9Nn0myiTas19v1vvlh_tFNyMDmAjxnBnsZqlXE6bhQaGz7m9eCH3E3bERllzrzKaM4fnZiscA3xSMs6eo3r0s_rugRA5KmMR0UdCvd7I6Qxg9S6syUxFBfVlD8pDempewF0-xhqBcZDIWa7sj5HN3_eBrLJw6VhRfUFbAChiE1GpPpNUBqFblocSOM6uwxKOm5v4oTfQYe3lwUUCVh_0bCm8y0VtPQcECQ5zpQmk0Bq3u79L-tJjctLTETZPh6FyBWUpwsmZhGZWhyZktuz_EUPpWErTVA-boc7wFm6YuBN3MTtVfUF1W8qudXghtMndioTACr-PYz4dsFlbtyx_iqhXhNfduoloDNGsPitv09TSfqcasVKsTcRuVcO9l5316NmDagJsLNiJxdBEqqMfWbL_EIx1sx4Pzf_YyJcIdE2Svr5jdEr5SvpHUIEDmgmNfdeDF6t3bfOLK93yGI0oVuTyZBgn3I9zT3ivQeaFebUPei274Nj2_yF6orDrdRLSagEQOT-Zci-dq4Kyr8ALjefJC6SMvIHEI5CvF0kjRNAtH2v6qOtIXPC6YIqz9VBo6jei45nykYrgjEsJPFbRRjKyRTS5l2NvktjxVy0)

```@startuml
title EPHEC QUEST - UML complet

' --- Packages / Modules ---
package "game.area" {
  class CreaArea {
    - __ident : str
    - __name : str
    + list_npc : list
    + near_area : list
    + simple_desc : str
    + long_desc : str
    + id() : str
    + name() : str
  }
  class InvalidAreaException
  class area_scripting {
    + load_csv_area() : dict
  }

}

package "game.npc" {
  class Npc {
    + id : str
    + name : str
    + description : str
    + idQuestion : list[]
    + __str__() : str
  }
  class npc_scripting {
    + load_csv_npc() : dict
  }

}

package "game.object" {
  class CreaObject {
    - __id : list[str]
    - __nom : str
    + descri : str
    + utilite : str
    + id() : list[str]
    + nom() : str
  }
  class InvalidObjectException
  class object_scripting {
    + load_csv_object() : dict
  }
}

package "game.player" {
  class Player {
    - __name : str
    + inv : list
    + health : int
    + current_area : str
    + current_script : str
    + save_path : str
    + add_inv(id_obj:str)
    + supp_inv(id_obj:str)
    + add_health(much:int)
    + supp_health(much:int)
    + move_area(new_area:str)
    + change_script(new_script:str)
    + name() : str
    + show_inv() : str
    + save()
    + load(path:str)
    + __str__() : str
  }


}

package "game.gui" {
  class GameGUI {
    - root : Tk
    - output_zone : Text
    - input_zone : Entry
    - info_frame : Frame
    - display_queue : list
    + display(text:str, time_to_show:int)
    + display_force(text:str)
    + animate_text()
    + handle_command(event)
    + update_info(player:Player)
    + clear_output()
    + quit_game()
    + starting_game()
  }
}

package "game.question" {
  class Question {
    + id : int
    + question : str
    + answers : list[str]
    - _correct_answer : int
    + correct_answer() : int
  }
  class question_scripting {
    + load_csv_question() : dict
  }
}

package "game.scripts" {
  class command_script_magnager {
    + handle_command_from_gui() : fct
  }
    class area_deplacement {
    + current_player : Player
    + step : int
    + area_deplacement(gui, command) : None
  }
    class exeption_saved_player {
    + SaveDirectoryError
  }
  class loading_saves {
    + player : Player
    + loading_saves(gui, command=None) : str|None
    + step : int
  }

  class saved_player {
    + saved_player() : list[str]
  }
    class speak_script {
    + speak_script(gui, command, npc_id) : None
  }
    class figth_script {
    + figth_script(gui, command, npc_id) : None
  }
}
' --- Relations ---
' Scripting -> Classes
area_scripting ..> CreaArea
npc_scripting ..> Npc
object_scripting ..> CreaObject
question_scripting ..> Question

' Scripting -> area_deplacement
area_scripting ..> area_deplacement
npc_scripting ..> area_deplacement
object_scripting ..> area_deplacement
question_scripting ..> area_deplacement

' GUI -> command_script_magnager
GameGUI ..> command_script_magnager

' loading_saves -> Player & saved_player
loading_saves ..> Player
loading_saves ..> saved_player

' area_deplacement -> speak_script -> figth_script
command_script_magnager ..> area_deplacement
command_script_magnager ..> speak_script
command_script_magnager ..> figth_script
command_script_magnager ..> loading_saves
loading_saves ..> area_deplacement
area_deplacement ..> speak_script
speak_script ..> figth_script

' Exceptions -> classes correspondantes
InvalidAreaException ..> area_scripting
InvalidObjectException ..> object_scripting
exeption_saved_player ..> saved_player

@enduml```