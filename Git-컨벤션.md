## 커밋 컨벤션
양식
"#이슈번호(feat,fix이외에는 이슈번호 없어도 상관없음)" + "공백" + "역할:" + "공백" + "커밋 메시지"<br>
ex) 
- **#1 feat: 이슈수정**
- **docs: README.md 생성및 일부수정**

## 역할
```
feat: 기능추가
fix: 버그수정
docs: 
refact: 리펙토링
style: 코드 스타일 변경
perf: 성능개선
build: 빌드 시스템또는 외부 종속성 관련 변경
hotfix: 운영서비스 긴급 버그 수정
```

## 유용한 깃 활용법
- 기본적인 푸시동작
```
#변경파일 스테이징
git add (스테이징할 파일)
#커밋메시지 작성
git commit -m "커밋메시지"
#깃허브 dev 브랜치에 푸시
git push origin dev
```
- origin main 에서 내려받은 상태로 개발했으나 origin dev브랜치에서 개발해야했을경우<br>
(origin dev브랜치는 내려받은후에 생성된 상황을 가정)
```
git add .
git commit -m "#1 feat: 로그인 기능 구현" 
#로컬에 dev브랜치 생성/ dev브랜치로 위치 변경
git checkout -b dev
#local main브랜치를 현재위치로 합침
git merge main
#local의 현재위치인 dev브랜치를 origin dev브랜치에 업로드(-u는 local과 origin 브랜치를 연결시키는 upstream의 의미이고 이후부터는 사용하지않아도됨)
git push -u origin dev
```
- 개발할때 코드사라질까봐 걱정인데 이슈번호와 커밋메시지 연결해야하니까 커밋을 제때 못하고 있을경우<br>
일단 커밋후 합치는기능을 사용할수있음
```
# 1. 일단 첫 커밋 메시지는 이슈 번호와 연동
git commit -m "#9 feat: 신규커밋 메시지"

# 2. 작업 중간에 커밋을 자주 생성
git commit -m "중간커밋1"
git commit -m "중간커밋2"
git commit -m "중간커밋3"

# 3. 현재 커밋 상태 확인
git log --oneline
# 예시 출력:
# abc1234 #9 feat: 신규커밋 메시지
# def5678 중간커밋1
# ghi9101 중간커밋2
# jkl1112 중간커밋3

# 4. 커밋 합치기 (최근 4개의 커밋)
git rebase -i HEAD~4

# 5. rebase 편집 창에서 다음과 같은 내용을 확인:
# pick abc1234 #9 feat: 신규커밋 메시지
# pick def5678 중간커밋1
# pick ghi9101 중간커밋2
# pick jkl1112 중간커밋3

# 6. 첫 번째 커밋은 유지하고 나머지는 squash로 변경
# pick abc1234 #9 feat: 신규커밋 메시지
# squash def5678 중간커밋1
# squash ghi9101 중간커밋2
# squash jkl1112 중간커밋3
# vim의 경우 :wq (저장후 닫기)/nano의 경우 ctrl + o , ctrl + x

# 7. rebase 편집 창에서 최종 커밋 메시지를 작성 (기존 메시지 정리)
# #9 feat: 신규커밋 메시지
# - 중간커밋1
# - 중간커밋2
# - 중간커밋3
# vim의 경우 :wq (저장후 닫기)/nano의 경우 ctrl + o , ctrl + x

# 8. 원격 브랜치에 푸시
git push origin dev
```
