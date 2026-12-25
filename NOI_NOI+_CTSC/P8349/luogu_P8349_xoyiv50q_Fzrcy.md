这个问题似乎没有 $\log$ 算法，于是我们朝根号分治方面想，设 $cnt_x$ 表示 $x$ 的出现次数，则我们按 $cnt_x \le B$ 分类讨论。

- 当 $cnt_x\le B$、$cnt_y\le B$ 时，我们直接将 $x$ 和 $y$ 的序列合并，暴力计算即可，时间复杂度 $O(qB)$。
- 当 $cnt_x\ge B$、$cnt_y\ge B$ 时，我们直接将 $x$ 和 $y$ 的序列合并，暴力计算即可，并用 `unordered_map` 保存，若遇到相同的直接查询即可。时间复杂度 $O(\frac{n^2}{B})$，证明：因为 $cnt_x\ge B$，所以最多只有 $\frac{n}{B}$ 个 $x$，所以 $\sum_{x}\sum_{y}cnt_x+cnt_y=\sum_{x}cnt_x\frac{n}{B}=\frac{n^2}{B}$。
- 当 $cnt_x\le B$、$cnt_y\ge B$ 时，我们发现 $y$ 中的许多点是不可能产生贡献的，例如当序列形如 `xyyyyyyyyxx` 时，中间的 $y$ 是不可能对答案产生贡献的，我们可以将其删去变成 `xyyyyxx` （$y$ 保留四个的原因是因为最左面的 $x$ 和最右面的 $x$ 不可能同时对答案产生贡献），我们发现 $y$ 中的无用点删去后序列大小是 $O(B)$ 的，暴力计算即可，时间复杂度最大为 $O(\frac{n^2\log n}{B})$。

```cpp
// qwq
#include <bits/stdc++.h>
#define gc getchar()
using namespace std;
typedef long long ll;
constexpr int N=3e5+20;
unordered_map<ll,ll>Ans;
vector<int>e[N];
ll b[N];
bool vis[N<<2]; ll s[N<<2];
set<int>P[N];
int a[N],n,q,c[N],num,B,typ[N];
inline void mer(int x,int y){
    int xn=e[x].size(),yn=e[y].size();
    int i=0,j=0; num=0;
    while(i<xn||j<yn){
        if(i==xn){c[++num]=e[y][j++];continue;}
        if(j==yn){c[++num]=e[x][i++];continue;}
        c[++num]=(e[x][i]<e[y][j]?(e[x][i++]):(e[y][j++]));
    }
}
inline ll calc(int x,int y){
    vis[n]=1; s[n]=0;
    ll ans=-1e18,sum=0;
    for(int i=1,cur=n;i<=num;i++){
        cur+=(a[c[i]]==x?1:-1),sum+=b[c[i]];
        if(vis[cur])
            ans=max(ans,sum-s[cur]),
            s[cur]=min(s[cur],sum);
        else vis[cur]=1,s[cur]=sum;
    }
    sum=0; vis[n]=0;
    for(int i=1,cur=n;i<=num;i++){
        cur+=(a[c[i]]==x?1:-1);
        vis[cur]=0;
    }
    return ans;
}
inline ll bl(int x,int y){return mer(x,y),calc(x,y);}
vector<set<int>::iterator>itr;
inline ll small_big(int x,int y){
    if(e[x].size()>e[y].size())swap(x,y); num=0;
    for(auto pos:e[x]){
        c[++num]=pos; auto it=P[y].lower_bound(pos);
        if(it!=P[y].begin()){
            --it,itr.push_back(it),c[++num]=*it;
            if(it!=P[y].begin())
                --it,itr.push_back(it),c[++num]=*it,++it;
            ++it;
        }
        if(it!=P[y].end()){
            itr.push_back(it),c[++num]=*it,++it;
            if(it!=P[y].end())itr.push_back(it),c[++num]=*it;
            --it;
        }
        for(auto it:itr)P[y].erase(it);
        itr.clear();
    }
    sort(c+1,c+num+1);
    ll res=calc(x,y);
    for(int i=1;i<=num;i++)
        if(a[c[i]]==y)P[y].insert(c[i]);
    return res;
}
inline int in();
inline void wr(ll x);
int main(){
    // freopen("a.in","r",stdin);
    // freopen("a.out","w",stdout);
    n=in(),q=in(),B=400;
    for(int i=1;i<=n;i++)
        e[a[i]=in()].push_back(i),P[a[i]].insert(i);
    for(int i=1;i<=n;i++)typ[i]=(e[i].size()<=B);
    for(int i=1;i<=n;i++)b[i]=in();
    while(q--){
        static int x,y;
        x=in(),y=in();
        if(Ans.count(1ll*x*(n+1)+1ll*y)){
            cout<<Ans[1ll*x*(n+1)+1ll*y]<<'\n';
            continue;
        }
        if(typ[x]==typ[y]){
            ll res=bl(x,y);
            Ans[1ll*x*(n+1)+1ll*y]=Ans[1ll*y*(n+1)+1ll*x]=res;
            wr(res),putchar('\n');
            continue;
        }
        ll res=small_big(x,y);
        Ans[1ll*x*(n+1)+1ll*y]=Ans[1ll*y*(n+1)+1ll*x]=res;
        wr(res),putchar('\n');
    }
    return 0;
}
inline int in(){
    int x=0,bo=0; char c;
    while(!isdigit(c=gc))if(c=='-')bo=1;
    while(isdigit(c))x=(x<<3)+(x<<1)+(c^48),c=gc;
    return bo?-x:x;
}
inline void wr(ll x){
    if(x<0)putchar('-'),x=-x;
    if(x>=10)wr(x/10);
    putchar(x%10+48);
}
```
