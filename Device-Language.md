Sometimes you want to detect the language setting on the device so that you cal localize content.  This is a short procedure that makes it easy to so that by passing the language setting to a string.


type
**    procedure CHECK_LANGUAGE;**
 protected
    procedure InitializeForm; override;
    procedure InitializeObject; override;
**    LANGUAGE: string;**


**procedure TForm1.CHECK_LANGUAGE;**
**var**
  **lang: string;**
**begin**

  **asm**
    **@lang = window.navigator.userLanguage || window.navigator.language;**
  **end;**

  **LANGUAGE:= LANG;**
**end;**
