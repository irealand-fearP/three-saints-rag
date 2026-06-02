# 깃헙에 올리는 법 (PUSH 가이드)

이 폴더는 **git 저장소로 이미 초기화 + 첫 커밋까지 완료**된 상태예요.
깃헙에 새 레포만 만들고 연결해서 push하면 됩니다.

> 이 `PUSH_GUIDE.md` 파일은 올린 뒤 지워도 됩니다 (레포에 남길 필요 없음).

---

## 1. 깃헙에서 빈 레포 만들기

1. github.com → 우측 상단 `+` → **New repository**
2. 레포 이름 예: `three-saints-rag`
3. **README, .gitignore, license는 추가하지 마세요** (이미 있어서 충돌나요) — 빈 레포로
4. `Create repository` 클릭
5. 만들어진 페이지에 나오는 주소 복사 (예: `https://github.com/내아이디/three-saints-rag.git`)

---

## 2. 이 폴더에서 명령어 실행

이 폴더(`repo`)를 압축 풀어둔 위치에서 터미널을 열고:

```bash
# 원격 저장소 연결 (위에서 복사한 주소로 교체)
git remote add origin https://github.com/내아이디/three-saints-rag.git

# 기본 브랜치 이름을 main 으로
git branch -M main

# 올리기
git push -u origin main
```

처음 push할 때 깃헙 로그인(또는 토큰)을 물어볼 수 있어요.
비밀번호 대신 **Personal Access Token**을 요구하면, 깃헙 Settings → Developer settings →
Personal access tokens 에서 토큰을 만들어 비밀번호 자리에 붙여넣으면 됩니다.

---

## 3. 확인

push가 끝나면 깃헙 레포 페이지를 새로고침 하세요.
README가 첫 화면에 보이고, 노트북·제안서·평가 폴더가 다 올라가 있으면 성공이에요.

> 노트북은 깃헙에서 바로 렌더링돼요 (위젯 메타데이터를 미리 정리해둬서 "Invalid Notebook" 에러 안 남).

---

## 팀원에게 공유할 때

깃헙 레포 주소(예: `https://github.com/내아이디/three-saints-rag`)를 그대로 주면 됩니다.
심사 제출용 "깃헙 링크"도 이 주소예요.

---

## 나중에 파일 수정하면

발표자료를 추가하거나 평가 점수를 갱신한 뒤:

```bash
git add -A
git commit -m "평가 결과 업데이트"
git push
```
