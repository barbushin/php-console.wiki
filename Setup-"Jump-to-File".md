# About

There is a feature in PHP Console called <strong>Jump to File</strong>. It allows you to open error/exception file line right in your text editor or IDE just by clicking on source button in error/exception notification popup:

![Error notification with clickable source](http://php-console.com/resources/jump_to_file.png)

To let it works you will need to register new protocol handler in your OS, that will bind links like `editor://open/?file=%file&line=%line` to execute editor command line like `"C:\Program Files\PhpStorm\PhpStorm.exe" --line "%line%" "%file%"`.

# Configure OS

## Windows

### 1. Create `run-editor.js` - protocol `editor://` handler in form of a batch file.</h4>

	// PhpStorm
	var editor = '"c:\\Program Files (x86)\\JetBrains\\PhpStorm 6.0.3\\bin\\PhpStorm.exe" --line %line% "%file%"';
	
	// NetBeans
	// var editor = '"C:\\Program Files\\NetBeans 6.9.1\\bin\\netbeans.exe" "%file%:%line%" --console suppress';
	
	// PHPEd
	// var editor = '"C:\\Program Files\\NuSphere\\PhpED\\phped.exe" "%file%" --line=%line%';
	
	// SciTE
	// var editor = '"C:\\Program Files\\SciTE\\scite.exe" "-open:%file%" -goto:%line%';
	
	// EmEditor
	// var editor = '"C:\\Program Files\\EmEditor\\EmEditor.exe" "%file%" /l %line%';
	
	// PSPad Editor
	// var editor = '"C:\\Program Files\\PSPad editor\\PSPad.exe" -%line% "%file%"';
	
	// gVim
	// var editor = '"C:\\Program Files\\Vim\\vim73\\gvim.exe" "%file%" +%line%';
	
	var url = WScript.Arguments(0);
	var match = /^editor:\/\/open\/\?file=(.+)&line=(\d+)$/.exec(url);
	if (match) {
	    var file = decodeURIComponent(match[1]).replace(/\+/g, ' ');
	    var command = editor.replace(/%line%/g, match[2]).replace(/%file%/g, file);
	    var shell = new ActiveXObject("WScript.Shell");
	    shell.Exec(command.replace(/\\/g, '\\\\'));
	}

### 2. Edit `run-editor.js` with actual path & arguments to your editor.
### 3. `run-editor.js` must be saved in path where it will be never deleted!
### 4. Create `editor.reg` - system Registry file that will register new protocol handler.

	REGEDIT4

	[HKEY_CLASSES_ROOT\editor]
	@="URL:editor Protocol"
	"URL Protocol"=""

	[HKEY_CLASSES_ROOT\editor\shell\open\command]
	@="wscript \"C:\\path\\to\\run-editor.js\" \"%1\""


### 5. Edit `editor.reg` with actual path to `run-editor.js`.
### 6. Execute `editor.reg` as Administrator.

## Linux

### 1. Create run-editor.sh - protocol "editor://" handler in form of a bash script.