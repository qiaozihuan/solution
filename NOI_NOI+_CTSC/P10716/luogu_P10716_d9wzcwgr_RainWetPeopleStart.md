先判掉 $k=1$ 的情况，此时输出 $1$ 即可。

此时合法的 $A$ 必然是 $S[1,i]$ 的 Border。

因为长度越小越容易满足限制，所以可以得出更进一步的结论：合法的 $A$ 在失配树上构成一段从根到 $u$ 的一个祖先的路径。

可以使用倍增的方式求出分界点，实现是需要 check $S[1,p]$ 中是否能放 $k$ 个 $S[1,x]$。

可以求出 $pos_{i,j}$ 表示最小的 $ps$ 使得 $S[1,ps]$ 内能放 $j$ 个 $S[1,i]$，如果 $ij>n$ 则 $pos_{i,j}$ 一定不合法，因此有效的 $pos_{i,j}$ 只有 $O(n\log n)$ 个。

然后，我们可以发现，$pos_{i,1}=i$，$pos_{i,j}$ 是 $pos_{i,j-1}+i$ 以后第一个位置满足其存在长为 $i$ 的 Border，这等价于这个位置在失配树上所对应的点在 $i$ 的子树里。

使用 set + 启发式合并维护子树里的元素，这样可以直接 lower_bound 求出 $pos_{i,j}$。

做完了，复杂度 $O(n\log^2n+q\log n)$。

:::info[代码]
```cpp
#include <bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
#define mk make_pair
#define ll long long
using namespace std;
const int N=2e5+10;
int n,q;string s;
int fail[N];
void kmp(){
    for(int i=2;i<=n;i++){
        int now=i-1;fail[i]=0;
        while(now){
            now=fail[now];
            if(s[now+1]==s[i]){
                fail[i]=now+1;break;
            }
        }
    }
}
vector<int> E[N];
int dep[N],fa[N][22];
set<int> st[N];vector<int> pos[N];
void dfs(int u,int pa){
    dep[u]=dep[pa]+1;fa[u][0]=pa;
    for(int i=1;i<=19;i++) fa[u][i]=fa[fa[u][i-1]][i-1];
    st[u].insert(u);
    for(auto v:E[u]){
        if(v==pa) continue;
        dfs(v,u);
        if(st[v].size()>st[u].size()){
            st[u].swap(st[v]);
        }
        for(auto ed:st[v]) st[u].insert(ed);
        st[v].clear();
    }
    if(u){
        pos[u].push_back(0);
        pos[u].push_back(u);
        int now=u;
        while(now<=n){
            now+=u;
            auto it=st[u].lower_bound(now);
            if(it==st[u].end()) break;
            else now=*it,pos[u].push_back(now);
        }
    }
}
void slv(){
    cin>>n>>s;
    s=' '+s+' ';kmp();
    for(int i=1;i<=n;i++){
        E[fail[i]].push_back(i);
        E[i].push_back(fail[i]);
    }dfs(0,0);
    auto chk=[&](int x,int p,int k){
        if(k>=pos[x].size()) return false;
        if(pos[x][k]<=p) return true;else return false;
    };
    cin>>q;
    for(int i=1;i<=q;i++){
        int p,k;cin>>p>>k;
        if(k==1){
            cout<<1<<'\n';
        }else{
            int now=p;
            for(int i=19;i>=0;i--){
                int x=fa[now][i];
                if(x)if(!chk(x,p,k)) now=x;
            }cout<<dep[now]-2<<'\n';
        }
    }
}
int main(){
    //freopen("1.in","r",stdin);
    //freopen("1.out","w",stdout);
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    int t=1;//cin>>t;
    while(t--) slv();
    cout.flush();
    cerr<<clock()*1.0/CLOCKS_PER_SEC<<endl;
    return 0;
}
```
:::
