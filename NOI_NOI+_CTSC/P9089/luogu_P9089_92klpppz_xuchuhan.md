好题阿。

首先后缀这个东西很不好看，我们可以把它 reverse 一下考虑前缀，这显然是等价的。

然后考虑对每一个字符串计算价值最后加和，所以现在处理一个字符串的子问题。可以设 $dp_i$ 表示以当前字符串第 $i$ 位为结尾的合法子串个数，那么答案显然是 $\sum_{i=1}^{size}dp_i$。

问题变为如何求出 $dp_i$。发现每个合法的子串都是由若干个前缀拼接而成的，那么我们考虑如何找到最后拼上的那个前缀，并以此为依据转移。那么我们可以找到所有 $s$ 中长度最小的一段前缀满足这段前缀是当前 $s_{1\sim i}$ 的后缀，设其长度为 $f_i$，则有 $dp_i\leftarrow dp_{i-f_i}+1$。

最后是如何求解 $f_i$。这个就是很板的 ac 自动机。把当前的 $s_i$ 放到 ac 自动机上跑，设当前处在的点为 $now$。从 $now$ 开始不断跳 $fail$，直到跳到 $t$ 使得 $fail_t=0$，这个点 $t$ 的长度就是最短的前缀的长度。

跳 $fail$ 求 $f$ 的过程我直接上了一个记忆化搜索处理，可能有点粗暴但是比较好理解。当然也可以在做 ac 自动机的时候顺便维护。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e6+5;
int n,tot,ans,son[N][26],fail[N],f[N],len[N],dp[N];
string s[N];
void ins(int x){
    int now=0;
    for(int i=0;i<s[x].size();i++){
        int ch=s[x][i]-'a';
        if(!son[now][ch])son[now][ch]=++tot;
        now=son[now][ch],len[now]=i+1;
    }
    return;
}
void build(){
    queue<int>q;
    for(int i=0;i<26;i++)if(son[0][i])q.push(son[0][i]);
    while(!q.empty()){
        int x=q.front();q.pop();
        for(int i=0;i<26;i++){
            if(son[x][i]){
                fail[son[x][i]]=son[fail[x]][i];
                q.push(son[x][i]);
            }
            else son[x][i]=son[fail[x]][i];
        }
    }
    return;
}
int dfs(int x){
    if(f[x])return f[x];
    if(!fail[x])return f[x]=len[x];
    return f[x]=dfs(fail[x]);
}
signed main(){
    cin>>n;
    for(int i=1;i<=n;i++)cin>>s[i],reverse(s[i].begin(),s[i].end()),ins(i);
    build();
    for(int i=1;i<=tot;i++)dfs(i);
    for(int i=1;i<=n;i++){
        int now=0;
        for(int j=0;j<s[i].size();j++){
            now=son[now][s[i][j]-'a'];
            ans+=(dp[j+1]=dp[j+1-f[now]]+1);
        }
    }
    cout<<ans;
    return 0;
}
```
