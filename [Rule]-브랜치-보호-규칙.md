

`main` 브랜치에 대한 보호 규칙은 다음과 같습니다.

- `Require pull request reviews before merging`

   지정된 횟수 만큼의 승인이 완료되어야 Merge가 가능하게 했습니다. 모든 사람의 리뷰를 요하기 때문에 2로 설정했습니다.
- `Dismiss stale pull request approvals when new commits are pushed`
  
   수정된 새로운 Pull Request를 요청하면 기존의 Pull Request를 삭제하는 옵션입니다.
- `Require review from Code Owners`
  
   지정된 Code Owner들의 승인을 받아야 Merge가 가능하도록 했습니다. 따라서 pr 요청하실때 나머지 두명을 지정해주시면 될듯 합니다
- `Include administrators`
  
   마지막으로 이 모든 사항을 administrators에게도 강제하기 위해 해당 옵션을 추가하였습니다.

자세한 세팅 내용은 Settings > Branch 혹은 [이곳](https://github.com/hunnit-log/iOS/settings/branch_protection_rules/18257718)에서 확인할 수 있습니다.
모든 내용은 [Git에 대해 알아보자 5. GitHub 추가 기능들](https://cupjoo.tistory.com/11)를 참고하였습니다.

