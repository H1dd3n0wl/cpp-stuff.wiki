# Structure

Any algorithm contains 4 files in one folder: README, CMakeLists.txt, hpp for source code of the algorithm and cpp for testing. the main file that you will need is hpp file where you will add the algorithm. After you added it, you should describe it at the readme file and add a task that uses this algorinhm(optional). If you added a task you can write a solution to it in `TEST(){...}` function with generating the answers (or getting them from your file) and comparing them with your results via `ASSERT_EQ()` method.

# How to add the algorithm

If you like to use only terminal, you can simply run the following line:
```sh
python3 ./tools/algo_template.py [category] [name]
```

Category and name properties are required. There are 4 categories at the moment: ds(data structure), math, graphs and strings. The name of the algorithm you provide by yourself.

if you are using vscode you can add tasks in .vscode/tasks.json file: Provide the name of the task and set other necessary arguments to run the command above. I use 4 tasks with inputting name to every of those category:

<details open>
  <summary>Example of tasks.json</summary>

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Generate graph algorithm",
            "command": "python3",
            "type": "shell",
            "group": "build",
            "args": ["./tools/algo_template.py", "graphs", "${input:name}"],
            "presentation": {
                "reveal": "never",
                "focus": false,
                "clear": true
            }
        },
        {
            "label": "Generate data structure",
            "command": "python3",
            "type": "shell",
            "group": "build",
            "args": ["./tools/algo_template.py", "ds", "${input:name}"],
            "presentation": {
                "reveal": "never",
                "focus": false,
                "clear": true
            }
        },
        {
            "label": "Generate strings algorithm",
            "command": "python3",
            "type": "shell",
            "group": "build",
            "args": ["./tools/algo_template.py", "strings", "${input:name}"],
            "presentation": {
                "reveal": "never",
                "focus": false,
                "clear": true
            }
        },
        {
            "label": "Generate math algorithm",
            "command": "python3",
            "type": "shell",
            "group": "build",
            "args": ["./tools/algo_template.py", "math", "${input:name}"],
            "presentation": {
                "reveal": "never",
                "focus": false,
                "clear": true
            }
        }
    ],
    "inputs": [
        {
            "id" : "name",
            "description": "name of algorithm",
            "type": "promptString"
        }
    ]
}
```

Tasks in example are in the build group, so you can simply choose one of them via `ctrl+shift+b` clicking:

![Screenshot_20230918_194714](https://github.com/H1dd3n0wl/cpp-stuff/assets/68597149/04a1006d-5a5b-4604-9367-7b608c4015e3)

And provide the name of the algorithm:

![Screenshot_20230918_194823](https://github.com/H1dd3n0wl/cpp-stuff/assets/68597149/31206a34-f9d6-4c42-bce9-cb438c58bcab)

</details>

After you add the algorithm new test will be added to the ctest system, so if you use vscode you need to refresh the tests at the *Testing* tab or it won't appear when you'll try to run tests:

![Screenshot_20230918_201214](https://github.com/H1dd3n0wl/cpp-stuff/assets/68597149/9ec39657-5da5-42df-b919-530414d097b4)
