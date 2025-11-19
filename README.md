```js
class DevStudent {
  constructor({ name, languages, tools, projects, learning, hobbies }) {
    this.name = name;
    this.languages = languages;
    this.tools = tools;
    this.projects = projects;
    this.learning = learning;
    this.hobbies = hobbies;
  }

  introduce() {
    return `Hi, I'm ${this.name}.`;
  }
}

const Jensen = new DevStudent({
  name: "Jensen",
  languages: ["JavaScript", "C#", "HTML", "CSS", "SQL"],
  tools: ["Node.js", "VS Code", "SQL Server", "Figma"],
  projects: {
    scriptoria: "text-based adventure with branching logic and stateful gameplay",
    hopQuiz: "web-based quiz with neumorphic UI elements",
    cloverHouse: "responsive multi-page restaurant website"
  },
  learning: ["Node.js and API building", "OOP in C#", "database design"],
  hobbies: ["knitting", "illustration", "tea-drinking"]
});

console.log(Jensen.introduce());

```

## Hi, I'm Jensen.
