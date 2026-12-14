# Speech model (backup copy)

faster-whisper "small" (Systran/faster-whisper-small @ 536b0662742c02347bc0e980a01041f333bce120, MIT licence),
mirrored here so Style Editor can still transcribe when Hugging Face can't be reached.

`model.bin` is split into parts under GitHub's 100 MB file limit. The app downloads each part, checks it, joins them and
checks the whole file (sha256 3e305921506d8872816023e4c273e75d2419fb89b24da97b4fe7bce14170d671) before using it.
