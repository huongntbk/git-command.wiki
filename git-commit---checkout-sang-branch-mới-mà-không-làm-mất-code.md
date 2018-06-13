
git checkout -b tmp-branch
git add file_commit
git checkout file_non_commit
git commit -m "comment"
git log --oneline  //để xem log
git fetch //để lấy những code mới và branch mới về
git checkout branch_main
git checkout -b new_branch //checkout sang branch muốn làm việc
git cherry-pick commit_id //lấy commit vừa commit lên đưa vào nhánh mới(lấy các file thay đổi)
git reset --mixed commit_id_after_commit_lastest //mix nó với commit trước đó để tiếp tục sửa 


