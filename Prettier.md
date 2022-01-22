# Prettier
Prettier is great, because it lets you focus on code instead of formatting - and it ensures that every collaborator adheres to the same standard. Big win.

How to get started:

## 1. Install the extension 

- Extensions (Ctrl+Shift+X)
- Search for `Prettier` 
- Install
<details>
<summary>Click for pic</summary>

![](https://i.imgur.com/WbAKPGr.png)

</details>

<br>

## 2. Activate Format on Save

- Ctrl+Shift+P
- Search for `Preferences: Open Settings (UI)`
- Search for `format on save` and check the checkbox.  

<details>
<summary>Click for pic</summary>

![](https://i.imgur.com/xJHphGk.png)

</details>

<br>

## 3. Configure vscode to use prettier
Two options:

- In Settings (of step 2) search for `Default Formatter` 
- Select `Prettier - Code formatter` in the dropdown

<details>
<summary>Click for pic</summary>

![](https://i.imgur.com/xJHphGk.png)

</details>

or

- Open a file in the repo 
- Ctrl+Shift+P
- Search for `format`
- Format Document.
- This will give you an option to select the desired formatter. Choose prettier.


-----

## Want to change how prettier formats code?

The configuration can be edited in `/package.json`.