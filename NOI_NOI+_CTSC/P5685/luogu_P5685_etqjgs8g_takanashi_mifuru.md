简要题意：

我们要求出两个串中有多少对公共回文子串。

解析：

你看到这个回文，很容易就想到先建一个回文自动机，然后考虑直接在回文树上面搜索，只有两个回文树都有值的时候我们才会往下搜索，每次往下搜就代表这两个回文子串在两个大串里面都存在，那你说我知道他们存在有什么用啊，我要知道他们有多少对啊，那我们就计算一下一个回文子串在一个大串里面出现了多少次，这个可以直接树上差分处理，然后就做完了，时间复杂度 $O(n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
class PAM{
    public:
    int nxt[500005][26];
    int fail[500005];
    int len[500005];
    int dep[500005];
    int cnt[500005];
    int diff[500005];
    int tot,now,n;
    string S;
    void getfail(){
        tot=2;
        fail[1]=2;
        fail[2]=2;
        len[1]=0;
        len[2]=-1;
        now=1;
        for(int i=1;i<=n;i++){
            while(S[i]!=S[i-len[now]-1]){
                now=fail[now];
            }
            if(!nxt[now][S[i]-'A']){
                nxt[now][S[i]-'A']=++tot;
                len[tot]=len[now]+2;
            }
            int cur=fail[now];
            now=nxt[now][S[i]-'A'];
            diff[now]++;
            if(fail[now]){
                continue;
            }
            while(S[i]!=S[i-len[cur]-1]){
                cur=fail[cur];
            }
            fail[now]=nxt[cur][S[i]-'A'];
            if(fail[now]==now)fail[now]=1;
        }
        for(int i=tot;i>=1;i--){
            cnt[i]+=diff[i];
            cnt[fail[i]]+=cnt[i];
        }
        cnt[1]=cnt[2]=0;
        return;
    }
}P,Q;
long long ans;
void dfs(int cur1,int cur2,int len){
    ans+=1ll*P.cnt[cur1]*Q.cnt[cur2];
    for(int i=0;i<26;i++){
        if(P.nxt[cur1][i]&&Q.nxt[cur2][i]){
            dfs(P.nxt[cur1][i],Q.nxt[cur2][i],len+2);
        }
    }
    return;
}
int main(){
    cin>>P.S;
    cin>>Q.S;
    P.n=P.S.size();
    Q.n=Q.S.size();
    P.S='?'+P.S;
    Q.S='?'+Q.S;
    P.getfail();
    Q.getfail();
    dfs(1,1,0);
    dfs(2,2,-1);
    printf("%lld\n",ans);
    return 0;
}
```
