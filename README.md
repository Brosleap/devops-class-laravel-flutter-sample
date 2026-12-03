# DevOps Conception Class

- Student: [vuth brosleap]

## Lesson 2: My CI/CD pipeline

- Project: [Flutter app + Laravel API]
- Trigger: [Push to practice branch]
- Target: [Staging + test device]

### Pipeline design

Develop -> Test -> Prepare Release -> Deploy -> Feedback

1. Develop: Code API api/documment/submit + upload documment | Developers | Committed code | [manual]
2. Test: Call AOI api/document + upload document | Developer & Tester |Test Result | [manual]
3. Prepare Release: tag app version v1.0.0 Build APK |Developer | Tagged code + APK | [auto/manual]
4. Deploy: Deploy API + Install APK | Operation & Tester | Running and test app | [manual]
5. Feedback: Try app: report issue | Tester & Developer | Improvement Issue | [manual]

### Controls

On test/build failure: ... | Release approval by: ...
After deployment, check: ... | If it fails: ...
Feedback for the next change: ...
Optional drawing: ![My pipeline](pipeline.png)
