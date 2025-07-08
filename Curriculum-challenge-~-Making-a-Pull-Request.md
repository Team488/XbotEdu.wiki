# 🔄 Lesson: Making a Pull Request (PR)

As you complete programming tasks, you'll submit your work using a **Pull Request** (PR). This lets your mentors/peers review your code before it becomes part of the main robot project. This is used every day in software jobs in industry as a best practice.

---

## 🧠 What is a Pull Request?

A **Pull Request** is a way to propose changes to the team's code. You're asking to "pull" your work into the official `main` branch.

We use PRs because:
- ✅ Code can be **reviewed before it’s merged**
- 🐛 Mistakes can be caught early
- 🧭 Your work stays separate from `main` until it’s ready

> 🚫 Never push directly to `main`. Always use a branch and a PR.

---

## 🌲 What is "merging into main"?

The `main` branch is the official version of the code — it’s what gets deployed to the robot.
When a PR is merged, your branch’s changes are added into `main` and everyone else will get them too.

---

## 🛠️ Steps: How to Make a Pull Request

### 1. Commit your work

If using github desktop you can do it there, or if you want to learn how to to do it from the terminal:

Open a terminal and run:

```bash
git add .
git commit -m "Add DriveToPosition exercise"
```

### 2. Push your branch to GitHub

Again if using github desktop you can push from there, or for the terminal approach:

Push it:

```bash
git push origin your-branch-name
```

### 3. Create the Pull Request

1. Go to your GitHub repo on github.com
2. Click the green **"Compare & pull request"** button
3. Fill in a title (e.g. `Add auto routine with shooter and drive`)
4. Add a short description of what you did
5. Make sure the PR is **from your branch → into `main`**
6. Click **Create pull request**

### 4. Request a review

- In the PR page, find the **Reviewers** section
- Add your teacher’s GitHub username (for Alex that's `aschokking`)

---

✅ (sort of) done! Your code is now ready to be reviewed. After review your reviewer will either Approve the PR in which case you can merge it, or they'll Request Changes that should be made. This iterative process continues until the PR is approved and then merged.

---


== Next Steps ==

Continue with the next curriculum challenge: [Rotating to a target orientation](Curriculum-challenge-~-Rotating-to-a-target-orientation)

