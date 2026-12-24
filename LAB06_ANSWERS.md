# Lab 06 คำตอบกลุ่ม (Team2 eiei)

## Q0 ตารางบทบาท
| สมาชิก | ชื่อ | username GitHub | บทบาท | ฟีเจอร์ | การ์ด | ผู้รีวิว PR ของ |
|---|---|---|---|---|---|---|
| 1 | | | Maintainer | factorial | ตัดสินการ merge | สมาชิก 2 |
| 2 | | | Scribe | average | Breaker | สมาชิก 3 |
| 3 | | | CI keeper | percent | X | สมาชิก 4 |
| 4 | | | Log reader | maximum | Y | สมาชิก 1 |

## Q1
ผล `echo $?` ครั้งแรก: `<วางผลจริง>` ครั้งที่สอง: `<วางผลจริง>`

CI ตัดสินผลจาก exit code ของคำสั่งในแต่ละ step ถ้าเป็น 0 จะขึ้น ✓ ถ้าไม่ใช่ 0 จะขึ้น ✗ ส่วน exit code 5 หมายถึงไม่ได้รันเทสต์เลย จึงยืนยันความถูกต้องของโค้ดไม่ได้ ถ้านับเป็น ✓ การตั้งชื่อไฟล์เทสต์ผิดหรือลบเทสต์จะผ่านเข้า main ได้

## Q2.1
| คำศัพท์ | บรรทัดใน ci.yml |
|---|---|
| workflow | ทั้งไฟล์ (`name: Python CI`) |
| event | `push:`, `pull_request:` |
| job | `test:` |
| runner | `runs-on: ubuntu-latest` |
| step ที่ใช้ uses | `actions/checkout@v5`, `actions/setup-python@v6` |
| step ที่ใช้ run | `pip install -r requirements.txt`, `pytest -v` |

ถ้าลบ step Checkout code runner จะไม่มีไฟล์ของ repository จึงหา `requirements.txt` ไม่เจอ job ล้มเหลวและไม่ได้รันเทสต์

## Q2.2
PR ที่เพิ่ม ci.yml ทำให้เกิด run `<จำนวนจริง>` ครั้ง จาก `pull_request` ตอนเปิด PR และ `push` ตอน merge เข้า main
ต้องรอให้ workflow รันก่อน เพราะ GitHub แนะนำรายชื่อ check จากที่เคยรายงานผลแล้ว ชื่อ check คือ `test` เพราะมาจาก job id ส่วน ci.yml คือชื่อไฟล์ และ Python CI คือชื่อ workflow

## Q3
| สมาชิก | Issue # | branch | PR # | run ของ PR (✓/✗) | conflict? | ผู้รีวิว |
|---|---|---|---|---|---|---|
| 1 | | feature/factorial | | | | |
| 2 | | feature/average | | | | |
| 3 | | feature/percent | | | | |
| 4 | | feature/maximum | | | | |

สาเหตุของ run ที่ ✗ (ถ้ามี): `<จาก log>`

## Q4.1
| สถานการณ์ | ผู้ถือการ์ด | PR # | run ✗ อยู่ที่ และบรรทัดสาเหตุ | แก้ด้วย PR # / กี่นาที |
|---|---|---|---|---|
| 4.1 | | | บน PR: `<จาก log>` | |
| 4.2 | X: / Y: | | บน main: `<จาก log>` | |

Ruleset กำหนดให้ต้องมีทั้ง Approve และ check `test` ผ่าน การ Approve จึงแทนผล CI ไม่ได้ ถ้าไม่ได้ติ๊ก Require status checks to pass PR นี้จะ merge ได้ทั้งที่ CI ✗ และโค้ดที่ผิดจะเข้า main

## Q4.2
PR ของ X ถูกทดสอบกับ main เดิมรวมการเปลี่ยนชื่อ multiply เป็น times ส่วน PR ของ Y ถูกทดสอบกับ main เดิมที่ยังมี multiply รวมกับ square โค้ดที่รวมทั้งสองอย่างไม่เคยถูกทดสอบ Git ไม่พบ conflict เพราะแก้คนละบรรทัด แต่ square ยังเรียกชื่อเก่า ตรงกับเหตุการณ์ในสไลด์ 3

## Q4.3
Require branches to be up to date บังคับให้ branch รวม main ล่าสุดและรัน CI ใหม่ก่อน merge จึงจับปัญหาได้ก่อนเข้า main ข้อเสียคือเมื่อทีมใหญ่ PR ต้องอัปเดตและรอ CI ซ้ำบ่อย เกิดคิวรอและใช้เวลา runner มากขึ้น

## Q5
`git log --oneline --graph --all`
*   0b233b1 (HEAD -> docs/answers, origin/main, origin/HEAD, main) Merge pull request #20 from tinnapatch-lang/fix/square-uses-times
|\
| * 8f2ee12 (origin/fix/square-uses-times) fix: square uses times
|/
*   366cbe6 Merge pull request #18 from tinnapatch-lang/feature/square
|\
| * 6b167aa (origin/feature/square) feat: เพิ่มฟังก์ชัน square พร้อมเทสต์
* |   b733a3d Merge pull request #16 from tinnapatch-lang/refactor/rename-multiply
|\ \
| |/
|/|
| * 4b3896d (origin/refactor/rename-multiply) refactor: เปลี่ยนชื่อ multiply เป็น times
|/
*   be7740d Merge pull request #14 from tinnapatch-lang/docs/add-docstring
|\
| * b7bd5fe (origin/docs/add-docstring, docs/add-docstring) fix: แก้ add ที่บวกเกิน 1
| * 25d78b9 docs: เพิ่ม docstring ให้ add
|/
*   e830ae9 Merge pull request #11 from tinnapatch-lang/feature/maximum
|\
| *   6b1ada2 (origin/feature/maximum) Merge branch 'main' into feature/maximum
| |\
| |/
|/|
* |   1284cb5 Merge pull request #10 from tinnapatch-lang/feature/percent
|\ \
| * \   fe3f052 (origin/feature/percent) Merge branch 'main' into feature/percent
| |\ \
| |/ /
|/| |
| * | fd9337a Add percent function and tests
| | *   2a9642f Merge branch 'main' into feature/maximum
| | |\
| |_|/
|/| |
* | |   477c7cb Merge pull request #8 from tinnapatch-lang/feature/factorial
|\ \ \
| * \ \   c1576c2 (origin/feature/factorial) Merge branch 'main' into feature/factorial
| |\ \ \
| |/ / /
|/| | |
* | | |   02b5dc1 Merge pull request #13 from tinnapatch-lang/ci/github-actions
|\ \ \ \
| |_|/ /
|/| | |
| * | | e0944db (origin/ci/github-actions, ci/github-actions) ci: add GitHub Actions workflow
| * | | f7a4509 (origin/feature/average, feature/average) Add average function and tests
|/ / /
| * / 45505ab feat: เพิ่มฟังก์ชัน factorial พร้อมเทสต์
|/ /
| * 4393985 feat: add maximum function and tests
|/
| * db97ef1 (origin/ci/add-workflow) ci: เพิ่ม workflow รันเทสต์อัตโนมัติ
|/
* 4308b12 (ci/add-workflow) chore: เริ่มโปรเจกต์ calculator พร้อมเทสต์ pytest
* 474281d Initial commit

`git shortlog -sn HEAD`
  17  tinnapatch-lang
     3  kanokwan2006
     2  krongkanpp
     2  tirakhunn-tech
