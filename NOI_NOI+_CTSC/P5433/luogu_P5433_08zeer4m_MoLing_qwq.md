题意：给定 $S$，对一个**回文**字符串 $T$ 满足 $T$ 为 $S$ 的子串，定义其权值 $w(T)$ 为其在 $S$ 中作为子串出现的所有位置的中点的编号之异或和。求 $\max w(T)$。

考虑枚举中点，用 Manacher 或着你喜欢的方式求出这个中点对应的长度为奇数、偶数的**最长**回文串。设这个回文串为 $A[1\dots k]$，则 $A[c+1\dots k-c]$ 也是回文串，并称 $f(A)=\{A[c+1\dots k-c]|c\in\N,c+1\le k-c\}$。设求出的这些最长回文串构成集合 $M$，则所有 $S$ 的回文子串即为 $\bigcup_{A\in M}f(A)$。

建出回文树（PAM），则每个 $f(A)$ 对应了其上的一条树链，即这个链上所有字符串以同一个点为中点在 $S$ 中出现一次。所以只要先做若干次树上链上异或，然后对树上所有点单点求值。树上差分即可。时间复杂度可以 $O(n)$，但我的代码是 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
using namespace __gnu_pbds;
#define N 1000009
#define ull unsigned long long
char s[N];
int T,n,tr[N][26],fail[N],len[N],pos[N],sum[N],cnt,l,r,mid,ans;
const ull bs=20241029;
ull e[N],f[N],g[N],hsh[N];
gp_hash_table<ull,int> mp;
void insert(int p,char c){
    s[p]=c;int k=pos[p-1];
    while(s[p-1-len[k]]!=c)k=fail[k];
    if(!tr[k][c-'a']){
        len[++cnt]=len[k]+2;
        for(int i=0;i<26;++i)tr[cnt][i]=0;
        int q=fail[k];while(s[p-1-len[q]]!=c)q=fail[q];
        fail[cnt]=tr[q][c-'a'];
        tr[k][c-'a']=cnt;
        if(len[cnt]==1)hsh[cnt]=c;
        else hsh[cnt]=hsh[k]*bs+c+c*e[len[cnt]-1];
        mp[hsh[cnt]]=cnt;
    }pos[p]=tr[k][c-'a'];
}
void dfs(int p){
    for(int i=0;i<26;++i)if(tr[p][i])dfs(tr[p][i]),sum[p]^=sum[tr[p][i]];
    if(p>1)ans=max(ans,sum[p]);
}
int main(){
    scanf("%d",&T);
    while(T--){
        memset(s,0,sizeof(s));
        scanf("%s",s+1);n=0;
        while(s[n+1])++n;
        len[0]=0,len[1]=-1,fail[0]=1,fail[1]=1,cnt=1,pos[0]=1;
        for(int i=0;i<26;++i)tr[0][i]=tr[1][i]=0;
        e[0]=1;for(int i=1;i<=n;++i)e[i]=e[i-1]*bs;
        f[0]=0;for(int i=1;i<=n;++i)f[i]=f[i-1]*bs+s[i];
        g[n+1]=0;for(int i=n;i>=1;--i)g[i]=g[i+1]*bs+s[i];
        mp.clear();
        for(int i=1;i<=n;++i)insert(i,s[i]);
        for(int i=0;i<=cnt;++i)sum[i]=0;
        for(int i=1;i<=n;++i){
            l=0;r=min(i-1,n-i);
            while(l<r){
                mid=(l+r+1)>>1;
                if(f[i-1]-f[i-1-mid]*e[mid]==g[i+1]-g[i+1+mid]*e[mid])l=mid;
                else r=mid-1;
            }
            sum[mp[f[i+l]-f[i-l-1]*e[l<<1|1]]]^=(i-1);
            l=0;r=min(i,n-i);
            while(l<r){
                mid=(l+r+1)>>1;
                if(f[i]-f[i-mid]*e[mid]==g[i+1]-g[i+1+mid]*e[mid])l=mid;
                else r=mid-1;
            }
            if(l)sum[mp[f[i+l]-f[i-l]*e[l<<1]]]^=(i-1);
        }
        ans=0;dfs(0);dfs(1);
        printf("%d\n",ans);
    }
    return 0;
}
```
