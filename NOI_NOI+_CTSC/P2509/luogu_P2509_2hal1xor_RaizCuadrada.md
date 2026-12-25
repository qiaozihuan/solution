紫题当之无愧。

## 思路

##### 第一种警告：

首先可以想到是 `RETURN` 使得代码不可达，于是，可以想到，以下形式：

```
PARAM A
IF A > 5 THEN        PARAM A
RETURN A      or     RETURN A
...                  ...
END IF
```

可以看到，省略号的地方不可达，因为前面有一个 `RETURN`，但是以下形式可达：

```
PARAM A
IF A > 5 THEN
RETURN A
END IF
...
```
因为跳出了 `IF`，所以省略号部分可以达到。

还有一种情况：

```
PARAM A B
IF A > 5 THEN
RETURN A
ELSE
RETURN B
END IF
...
```

因为 `IF` 和 `ELSE` 一定能执行一个，所以省略号的地方还是不可达。

##### 第二种警告：

首先，不可达的代码不参与此警告。

可以想到，不可达的一定包含以下情况：

```
PARAM A
IF B > 5 THEN
    or
PARAM A
C = B
```

因为没有出现过变量，所以未初始化。

但以下情况是不警告的：

```
PARAM A
IF A > 5 THEN
B = A
IF A > 6 THEN
D = B
END IF
END IF
```

因为 `IF` 外定义过变量，内嵌的 `IF` 还是能用。

以下情况发出警告：

```
PARAM A
IF A > 5 THEN
B = A
END IF
RETURN B
```
因为变量定义在 `IF` 里，所以在 `IF` 外不能使用。

以下情况不警告：

```
PARAM A
IF A > 5 THEN
B = A
ELSE
B = 1
END IF
RETURN B
```

因为 `IF` 和 `ELSE` 必有一个会执行，所以不警告。

至此，两种警告都完成了。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
int n=1,r[55],p[55],ans1[55],e[55];
vector<char>ans2[105];
string s[55];
pair<int,bool> dfs(int start,int end,int state){
    bool reaches=true;
    for(int i=start;i<=end;i++){
        if(s[i]=="ELSE"||s[i]=="END IF")continue;
        if(!reaches){
            ans1[i]=1;
            continue;
        }
        if(ans1[i])continue;
        if(~s[i].find("THEN")){
            for(int j=2;j<(int)s[i].size()-5;j++)
                if('A'<=s[i][j]&&s[i][j]<='Z')
                    if(!(state>>(s[i][j]-64)&1))ans2[i].push_back(s[i][j]);
            int then_end=e[i]?e[i]-1:r[i]-1;
            pair<int,bool> tr=dfs(i+1,then_end,state);
            if(e[i]){
                pair<int,bool> er=dfs(e[i]+1,r[i]-1,state);
                if(tr.second&&er.second)state=tr.first&er.first;
                else if(tr.second)state=tr.first;
                else if(er.second)state=er.first;
                else reaches=false;
            }else{
                if(tr.second)state=state&tr.first;
            }
            i=r[i];
        }
        else if(~s[i].find("=")){
            for(int j=2;j<s[i].size();j++)
                if('A'<=s[i][j]&&s[i][j]<='Z')
                    if(!(state>>(s[i][j]-64)&1))ans2[i].push_back(s[i][j]);
            state|=1<<(s[i][0]-64);
        }
        else if(~s[i].find("RETURN")){
            if(s[i].size()>7&&'A'<=s[i][7]&&s[i][7]<='Z')
                if(!(state>>(s[i][7]-64)&1))ans2[i].push_back(s[i][7]);
            reaches=false;
        }
    }
    return {state,reaches};
}

int main(){
    while(getline(cin,s[n])){
        if(!s[n].empty()&&s[n].back()=='\r')s[n].pop_back();
        if(!s[n].empty()&&s[n].back()==' ')s[n].pop_back();
        n++;
    }
    n--;
    for(int i=1;i<=n;i++){
        if(~s[i].find("THEN")){
            int cnt=0;
            stack<int>st;
            for(int j=i;j<=n;j++){
                if(~s[j].find("THEN"))cnt++,st.push(j);
                else if(s[j]=="END IF"){
                    cnt--;
                    st.pop();
                    if(!cnt){r[i]=j;break;}
                }
                else if(s[j]=="ELSE"&&cnt==1&&!e[i])e[i]=j;
                else if(s[j]!="ELSE")p[j]=st.top();
            }
        }
    }
    int state=0;
    for(int i=6;i<s[1].size();i++)
        if(s[1][i]!=' ')state|=1<<(s[1][i]-64);
    dfs(2,n,state);
    for(int i=1;i<=n;i++){
        sort(ans2[i].begin(),ans2[i].end());
        ans2[i].erase(unique(ans2[i].begin(),ans2[i].end()),ans2[i].end());
    }
    for(int i=1;i<=n;i++){
        if(s[i]=="END IF"||s[i]=="ELSE")continue;
        if(ans1[i])cout<<"Line "<<i<<": unreachable code"<<"\n";
        for(char u:ans2[i])
            cout<<"Line "<<i<<": variable "<<u<<" might not have been initialized"<<"\n";
    }
    return 0;
}
```

##### 完结撒花。
