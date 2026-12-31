[Lee esta página en español](README.md)

# NexoCert · Learning Lab

A web site to prepare for the Microsoft AI-103 certification with lessons, questions and review cards.

**[Open NexoCert](https://svn11x.github.io/nexocert/)**

![The NexoCert page with its study menu and the path of the AI-103 exam.](docs/images/capture-home.en.svg)

## The idea in one minute

You want to take the AI-103 exam, about building AI applications on Azure. You have many loose links and you do not know what you already studied.

With NexoCert you follow an order:

1. **📚 Learn.** Read lessons with cases and practice.
2. **🃏 Review.** The cards come back when it is time to see them again.
3. **📝 Practice.** Answer questions and mock exams, and try labs.
4. **📈 Follow.** Check your progress and what to study next.

The content is original, still in development and not yet reviewed by an independent person. Passing a mock exam does not mean you will pass the exam. NexoCert is not affiliated with Microsoft. The site is in Spanish.

## Words you will find

| Word | What it means |
| --- | --- |
| Certification | An exam by a company that shows you can use its technology. |
| Azure | The Microsoft service to use computers over the internet. |
| Mock exam | A practice test similar to the real one. |
| Lab | An interactive exercise. Here it does not use real Azure services. |
| Backup | A copy of your progress kept in a file. |

## Quick start

To study, just [open the page](https://svn11x.github.io/nexocert/). It asks for no account. To try changes on your computer you need [Git](https://git-scm.com/downloads) and [Node.js](https://nodejs.org/) 22.12 or later, the program that runs the project. Type this in a terminal, the window where you give orders with text:

```bash
git clone https://github.com/SVN11X/nexocert
cd nexocert
npm install -g pnpm@11.25.0
pnpm install --frozen-lockfile
pnpm dev
```

The last line shows a local address. Open it in the browser.

## One step further: what happens inside

![The content comes with the page, you study in it and your progress is kept in your browser.](docs/images/how-it-works.en.svg)

The content comes inside the web site, so there is no server of its own behind it. Your progress is kept in the browser you use. It does not sync between computers. To move to another computer, open **Datos y configuración** and export your backup. If you delete the browser data, you can lose your progress.

## Go deeper

The documents are in Spanish.

| If you want to | Read |
| --- | --- |
| See the content figures, commands and publishing | [Reference](docs/reference.md) |
| Know which exam topics are covered | [Coverage](docs/AI103_COVERAGE.md) |
| Know where the content comes from | [Sources](docs/SOURCES.md) |
| Know what was tested and what was not | [Testing](docs/TESTING.md) |
| Add another exam | [Adding exams](docs/ADDING_EXAMS.md) |
| Understand the code | [Architecture](docs/ARCHITECTURE.md) |

## Contributing

Read the [contributing guide](CONTRIBUTING.md) before you propose a change.

## License

The code and the original content use the [MIT](LICENSE) license, which allows using and changing them.
