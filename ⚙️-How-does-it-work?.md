
## 🔧 Firmware Installation

### `extract` function

```c
void extract(void)
{
    cleanup();
    psvDebugScreenClear();
    psvDebugScreenPrintf("Extracting TOOL.PUP...\n");
    scePlayStartionUpdatePackageExtractStage1("ux0:/TOOL.PUP");
}
```

**Explanation:**

This function performs three actions:

1. Calls `cleanup()` to prepare the environment (presumably deletes old data or resets variables).
2. Clears the screen using `psvDebugScreenClear()`.
3. Prints the message "Extracting TOOL.PUP..." to the screen.
4. Calls a function `scePlayStartionUpdatePackageExtractStage1()` to begin extracting a PlayStation update package (PUP) file from the path `ux0:/TOOL.PUP`.

---

### `scePlayStartionUpdatePackageExtractStage1`

```c
int scePlayStartionUpdatePackageExtractStage1(char *ext_pup_path) {
	SceUID file_check = sceIoOpen(ext_pup_path, SCE_O_RDONLY, 0);
	if(file_check < 0){
		return file_check;
	}

	ScePlayStartionUpdatePackageHeader1 header;
	sceIoPread(file_check, &header, sizeof(ScePlayStartionUpdatePackageHeader1), 0);
	sceIoPread(file_check, temp_buff, sizeof(temp_buff), 0);

	if(BYTE_SWAP_64(header.magic) != 0x5343455546000001){
		return -1;
	}

	sceGetPlayStartionUpdatePackageInfo(&header);

	sprintf(pup_dec_dir, "ur0:/pup_out/");
	NotExistMkdir(pup_dec_dir);

	for(int i=0;i<header.file_count;i++){
		scePlayStartionUpdatePackageExtractFiles(pup_dec_dir, file_check, i, header.file_count, temp_buff);
	}
	sceIoClose(file_check);
	return 0;
}
```

**Explanation:**

This function extracts a PlayStation PUP file:

1. Opens the file `ext_pup_path` in read-only mode.
2. If the file can't be opened, it returns the error code.
3. Reads the PUP header structure into `header`.
4. Reads a block of data into `temp_buff` for temporary use.
5. Validates the magic number of the PUP file after swapping its byte order — checks if it matches `0x5343455546000001` (SCEUF + version).
6. Calls a function to process the header (`sceGetPlayStartionUpdatePackageInfo`).
7. Creates a directory `ur0:/pup_out/` if it doesn't exist.
8. Iterates over each file in the PUP and extracts them using `scePlayStartionUpdatePackageExtractFiles`.
9. Closes the file.
10. Returns 0 to indicate success.

---

## 🎭 Console ID Spoofing

### Purpose:

This section shows how to spoof different PlayStation console types by modifying the **ProductCode** inside the console's PlayStation-specific ID structure (`pscode`).

Each console has a different value for the 4th byte (`0x102`, `0x101`, etc.):

---

### Testkit Spoof (DEX)

```c
unsigned char testkit_pscode[0x8] = {
	0x00, 
    0x01, 
    0x01, 
    0x02, //ProductCode = 0x102 = Testkit
    0x00, 
    0x10, 
    0x00, 
    0x03
};
```

### Devkit Spoof (TOOL)

```c
unsigned char testkit_pscode[0x8] = {
	0x00, 
    0x01, 
    0x01, 
    0x01, //ProductCode = 0x101 = Devkit
    0x00, 
    0x10, 
    0x00, 
    0x03
};
```

### Internal Test Unit (Prototype // TEST)

```c
unsigned char testkit_pscode[0x8] = {
	0x00, 
    0x01, 
    0x01, 
    0x00, //ProductCode = 0x100 = Internal Test Unit
    0x00, 
    0x10, 
    0x00, 
    0x03
};
```

These `pscode` arrays are likely injected or patched somewhere in the kernel or system calls to make the system behave like a devkit, testkit, or prototype unit.

---

## 🧪 DevMode Enabler

```c
hook = taiHookFunctionExportForKernel(KERNEL_PID,
		&ref_hook, 
		"SceVshBridge",
		0x35C5ACD4, //SceVshBridge
		0x641890D8, //vshSblSsIsDevelopmentMode
		returntrue);
```

**Explanation:**

This line sets up a **kernel-mode hook** using `taiHookFunctionExportForKernel` (from taiHEN, a plugin framework for PS Vita):

* It hooks the function `vshSblSsIsDevelopmentMode`, which normally checks whether the system is in development mode.
* The hook replaces it with `returntrue`, a function that always returns `true`, forcing the system to believe it’s always in **Development Mode**.

This is commonly used to unlock debug features or install devkit/testkit-only firmware or packages on retail hardware.

---

## 🔚 Summary

You’re building a firmware installer and console mode spoofer for the PS Vita. Here's what each section does:

* `extract()` kicks off the firmware unpacking.
* `scePlayStartionUpdatePackageExtractStage1()` processes and extracts files from a `.PUP` firmware file.
* The spoofing code fakes the console's identity as a testkit, devkit, or internal prototype.
* The kernel hook forces the system into "Development Mode", enabling features usually restricted to dev or test units.

Let me know if you want help integrating this into a full plugin or app!
