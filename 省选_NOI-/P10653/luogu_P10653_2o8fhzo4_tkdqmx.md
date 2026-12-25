本篇题解中片段的定义及记号 $S[l,r]$ 的含义与题面相同。

先将 $S$ 拆成若干片段，记第 $i$ 个片段的符号为 $ops_i$，长度为 $len_i$，左右端点为 $l_i$ 和 $r_i$。对于任意 $l_i$ 和 $r_i$，如果 $T[l_i,r_i]$ 的字符不全相同则一定输出 `No`，否则令这个字符为 $opt_i$。

可以发现当存在 $i$ 满足 $ops_i=opt_{i+1}$ 且 $ops_{i+1}=opt_{i}$ 也一定输出 `No`，因为由前面的定义可得 $ops_i\neq ops_{i+1}$，如果要将 $S$ 变成 $T$，就一定需要分别将 $i$ 和 $i+1$ 改变符号，但如果改变一个过后 $i$ 和 $i+1$ 就会变成同一片段，符号会始终保持相同，即无法分别改变。

判掉这两个情况过后会发现如果此时 $ops_i\neq opt_i$，则一定有 $ops_{i-1}=opt_{i-1}=ops_{i+1}= opt_{i+1}$，又因为操作完后会将 $ops_i$ 变为 $opt_i$，所以一定有所有的 $opt_i$ 相等且 $ops_i=opt_i$ 和 $ops_i\neq opt_i$ 会交替出现，这样就会发现操作完一个 $ops_i\neq opt_i$ 后，可操作片段只会增加不会减少，所以只需要每次随便操作一个可操作片段即可。

考虑维护这个过程，一开始先把所有的可操作片段塞入操作队列，操作后就可以直接与左右的片段合并，再看合并后的片段左右的能不能操作即可，使用并查集是容易做到的。

::::info[时间复杂度 $O(\sum\lvert S_i\rvert)$，点此查看代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1000005;
queue<int> q;char s[N],t[N];
struct DSU{
    int d[N];
    void init(int n){iota(d,d+n+1,0);}
    void merge(int x,int y){d[find(x)]=find(y);}
    int find(int x){return d[x]==x?x:d[x]=find(d[x]);}
}dsu;
void solve(){
    cin>>s>>t;int n=strlen(s);
    copy(s,s+n,s+1),copy(t,t+n,t+1);
    vector<int> ops(1,0),opt(1,0),len(1,0);
    for(int i=1,j=1;i<=n;i=j){
        while(j<=n&&s[i]==s[j])  j++;
        for(int k=i;k<j;k++)
            if(t[k]!=t[i])
                return cout<<"No\n",void();
        len.push_back(j-i);
        ops.push_back(s[i]=='+');
        opt.push_back(t[i]=='+');
    }
    int m=len.size()-1;
    len.push_back(0),dsu.init(m+1);
    vector<int> l(m+2,0),r(m+2,0),vis(m+2,0);
    for(int i=2;i<=m;i++)
        if(ops[i]==opt[i-1]&&ops[i]!=opt[i])
            return cout<<"No\n",void();
    iota(l.begin(),l.end(),0);
    iota(r.begin(),r.end(),0);
    auto work=[&](int i)->void{
        if(ops[i]==opt[i]||vis[i])  return;
        int tmp1=len[dsu.find(i-1)];
        int tmp2=len[dsu.find(i+1)];
        if(len[i]>=max(tmp1,tmp2))  return;
        vis[i]=1,q.push(i);
    };
    for(int i=1;i<=m;i++)  work(i);
    auto merge=[&](int i)->void{
        if(i!=1){
            int x=dsu.find(i-1);
            dsu.d[x]=i,l[i]=l[x],len[i]+=len[x];
        }
        if(i!=m){
            int x=dsu.find(i+1);
            dsu.d[x]=i,r[i]=r[x],len[i]+=len[x];
        }
    };
    while(!q.empty()){
        int x=q.front();q.pop(),merge(x);
        if(l[x]!=1)  work(dsu.find(l[x]-1));
        if(r[x]!=m)  work(dsu.find(r[x]+1));
    }
    for(int i=1;i<=m;i++)
        if(ops[i]!=opt[i]&&!vis[i])
            return cout<<"No\n",void();
    return cout<<"Yes\n",void();
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(nullptr),cout.tie(nullptr);
    int t;cin>>t;while(t--)  solve();
}
```
::::
