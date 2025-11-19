```dataviewjs
//dv.table(["Name", "pr"], dv.pages().map(p => [p.file.name, p.pr]));
console.log("running");

const baseFolder = "Homelab/services"

const statusProp = "prstatus";
const typeProp = "prtype";

const validStatus = ["Failed", "Created", "Future"];
const validType   = ["LXC", "VM", "DOCKER"];

const autoCreateFolders = true;

function getNested(obj, path) {
    return path.split(".").reduce((acc, k) => acc?.[k], obj);
}

for (let page of dv.pages().where(p =>
    getNested(p, statusProp) && getNested(p, typeProp)
)) {
    const status = getNested(page, statusProp);
    const type   = getNested(page, typeProp);

    if (!validStatus.includes(status)) {
        dv.paragraph(`❌ Invalid status "${status}" in ${page.file.name}`);
        continue;
    }
    if (!validType.includes(type)) {
        dv.paragraph(`❌ Invalid type "${type}" in ${page.file.name}`);
        continue;
    }

    const typeFolder = type.toLowerCase();
    const statusFolder = status.toLowerCase();

    const targetFolder =
        baseFolder
            ? `${baseFolder}/${statusFolder}/${typeFolder}/`
            : `${statusFolder}/${typeFolder}/`;

    const filename = `${page.file.name}.md`;
    const newPath = `${targetFolder}${filename}`;

    // Get source file
    const file = app.vault.getAbstractFileByPath(page.file.path);
    if (!file) {
        dv.paragraph(`⚠️ File not found: ${page.file.path}`);
        continue;
    }

    if (autoCreateFolders) {
        await app.vault.createFolder(targetFolder).catch(() => {});
    }

    try {
        await app.fileManager.renameFile(file, newPath);
        dv.paragraph(`➡️ **${filename}** → **${newPath}**`);
    } catch (err) {
        dv.paragraph(`❗ Error moving ${filename}: ${err}`);
    }
}
```
