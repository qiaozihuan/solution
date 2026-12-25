版。

题意，给定若干个模式串，求有多少个长度为 $n$ 的字符串，使得任何一个模式串不是其子串。

好的，多模式串匹配，直接拍个 AC 自动机上去。

一个字符的加入本质是在一个状态来到另一个状态。

而匹配状态是不可以到达的。匹配的点即是 trie 树上所有给出字符串对应的点及其 fail 树上它的子树，这些不可以到达的点在一次 dfs 就可以出来。

把这些点删去，问题转化为：从一个点开始有多少条长度为 $n$ 的路径。

好的这是经典的图论问题，答案为邻接矩阵的 $n$ 次方。矩阵优化即可。

时间复杂度 $O(L^3\log n)$。

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
const int mod=1e9+7;
int ch[106][26],fail[105],nxt[105][26];
int n,cnt;
bool book[105];
// vector<int>vec[105];
string str;
queue<int>q;
long long sum[105][105]={};
long long ans[105][105],B[105][105];
long long m;
int main(){
    cin>>m>>n;
    for(int i=1;i<=n;i++){
        int nmscnlpfd;
        cin>>nmscnlpfd;
        cin>>str;
        int p=0;
        for(int j=0;j<str.size();j++){
            if(!ch[p][str[j]-'a'])ch[p][str[j]-'a']=++cnt;
            p=ch[p][str[j]-'a'];
        }
        book[p]=1;
    }
    for(int i=0;i<26;i++)if(ch[0][i]){
        nxt[0][i]=ch[0][i];
        q.push(ch[0][i]);
        // vec[0].push_back(ch[0][i]);
    }
    while(!q.empty()){
        int u=q.front();q.pop();book[u]|=book[fail[u]];
        for(int i=0;i<26;i++){
            if(!ch[u][i]){
                nxt[u][i]=nxt[fail[u]][i];
                continue;
            }
            nxt[u][i]=ch[u][i];
            fail[ch[u][i]]=nxt[fail[u]][i];
            // vec[nxt[fail[u]][i]].push_back(ch[u][i]);
            q.push(ch[u][i]);
        }
    }
    for(int i=0;i<=cnt;i++)for(int j=0;j<26;j++){
        if(!(book[i]||book[nxt[i][j]]))B[i][nxt[i][j]]++;
        
    }
    for(int i=0;i<=cnt;i++)ans[i][i]=1;
    while(m){
        if(m&1){
            for(int i=0;i<=cnt;i++)for(int j=0;j<=cnt;j++)sum[i][j]=0;
            for(int i=0;i<=cnt;i++)for(int j=0;j<=cnt;j++)for(int k=0;k<=cnt;k++)sum[i][j]=(sum[i][j]+B[i][k]*ans[k][j]%mod)%mod;
            for(int i=0;i<=cnt;i++)for(int j=0;j<=cnt;j++)ans[i][j]=sum[i][j];
        }
        m>>=1;
        for(int i=0;i<=cnt;i++)for(int j=0;j<=cnt;j++)sum[i][j]=0;
        for(int i=0;i<=cnt;i++)for(int j=0;j<=cnt;j++)for(int k=0;k<=cnt;k++)sum[i][j]=(sum[i][j]+B[i][k]*B[k][j]%mod)%mod;
        for(int i=0;i<=cnt;i++)for(int j=0;j<=cnt;j++)B[i][j]=sum[i][j];
    }
    long long S=0;
    for(int i=0;i<=cnt;i++)if(!book[i])S=(S+ans[0][i])%mod;
    cout<<S<<"\n";
    return 0;
}
```
