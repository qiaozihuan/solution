### [P9068 [Ynoi Easy Round 2022] 超人机械 TEST_95](https://www.luogu.com.cn/problem/P9068)

---

要求统计本质不同逆序对数量，这个直接放在序列上做很困难，考虑从值域的角度解决。我们设 $f_x,l_x$ 分别表示 $x$ 在序列中第一次出现和最后一次的位置，则 $(x,y)$ 能对答案作出贡献当且仅当 $x>y\land f_x<l_x$。每一次修改对 $f_x,l_x$ 的变化数量是 $O(1)$ 的，这个可以用 `set` 维护每种数字出现的位置维护。

考虑计算每次修改对答案的贡献（它对修改的时刻及之后所有时刻的答案都有贡献），修改可以看作一个五元组 $(t,x,0/1,y,k)$，表示表示在 $t$ 时刻，将 $f_x$ 或 $l_x$ 修改为 $y$，且贡献系数为 $k$（$k\in\{1,-1\}$）。则有：

- $(t,x,0,y,k)$ 对答案的贡献为：

$$k\sum_{(t',x',1,y',k')} k' [t'<t\land x>x'\land y<y']$$

- $(t,x,1,y,k)$ 对答案的贡献为：

$$k\sum_{(t',x',0,y',k')} k'[t'<t\land x'>x\land y'<y]$$

这是一个三维偏序，使用 cdq 分治以保证空间线性。

如果你的时间被卡了，请注意不要创建过多无用修改（只在 $f_x,l_x$ 改变时修改才有意义）。

---

:::success[代码]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
using ll=long long;
using db=double;
using pii=pair<int,int>;
#define FOR(i,a,b) for(int i=(a),EEE##i=(b); i<=EEE##i; i++)
#define REV(i,a,b) for(int i=(a),EEE##i=(b); i>=EEE##i; i--)
#define CLOSE_TIE ios::sync_with_stdio(0); cin.tie(0); cout.tie(0);
#define psbk emplace_back
#define endl '\n'
#ifndef ONLINE_JUDGE
template <typename T>
void _outval(string s,int p,const T &t){cerr<<s.substr(p,s.length()-p)<<'='<<t<<endl; }
template <typename T, typename... Args>
void _outval(string s,int p,const T &t,const Args &...rest){
    string n; while(s[p]!=',') n+=s[p++]; cerr<<n<<'='<<t<<", ";
    _outval(s,p+1,rest...);}
#define outval(...) _outval(#__VA_ARGS__,0,__VA_ARGS__)
#define outarr(aaa,be,ed)\
{cerr<<(#aaa)<<": ";\
FOR(iii,be,ed)cerr<<'['<<iii<<"]="<<aaa[iii]<<", "; cerr<<endl;}
#endif
#ifdef ONLINE_JUDGE
#define outval(...) ;
#define outarr(...) ;
#endif
const int N=1e5+5;
int n,m,a[N],fir[N],ed[N],Q;
ll ans[N];
struct Node{
    //(x,y,t,z,k)，把 x 的 fir/ed 改为 y，在 z 时刻，贡献系数为 k
    int x,y,z,k;
    bool t;
}b[(N<<3)+(N<<1)];
struct BIT{
    #define lb (p&-p)
    int t[N];
    void upd(int p,int k){++p; for(;p<=n+2;p+=lb) t[p]+=k;}
    int qry(int p){
        ++p;
        int res=0; for(;p;p-=lb) res+=t[p]; return res;
    }
}T;
set<int> pos[N];
inline bool cmp1(const Node &a,const Node &b){return a.x<b.x;}
void cdq(int l,int r){
    if(l==r) return;
    int mid=(l+r)>>1;
    cdq(l,mid), cdq(mid+1,r);

    sort(b+l,b+mid+1,cmp1); sort(b+mid+1,b+r+1,cmp1);
    int i,j; for(i=l,j=mid+1; j<=r; j++){
        for(; i<=mid&&b[i].x<b[j].x; i++){
            if(b[i].t) T.upd(b[i].y,b[i].k);
        }
        if(!b[j].t) ans[b[j].z]+=b[j].k*(T.qry(n)-T.qry(b[j].y));
    } FOR(k,l,i-1) if(b[k].t) T.upd(b[k].y,-b[k].k);

    for(i=mid,j=r; j>mid; j--){
        for(; i>=l&&b[i].x>b[j].x; i--){
            if(!b[i].t) T.upd(b[i].y,b[i].k);
        }
        if(b[j].t) ans[b[j].z]+=b[j].k*T.qry(b[j].y-1);
    } FOR(k,i+1,mid) if(!b[k].t) T.upd(b[k].y,-b[k].k);
}
int main(){
#ifndef ONLINE_JUDGE
    freopen("in.txt","r",stdin);
#endif
    CLOSE_TIE
    cin>>n;
    FOR(i,1,n) cin>>a[i], pos[a[i]].insert(i);
    FOR(i,1,n){
        if(pos[i].empty()) fir[i]=n+1,ed[i]=0;
        else fir[i]=*pos[i].begin(),ed[i]=*pos[i].rbegin();
        b[++m]={i,fir[i],0,1,0};
        b[++m]={i,ed[i],0,1,1};
    }
    cin>>Q;
    FOR(i,1,Q){
        int x,y; cin>>x>>y;
        pos[a[x]].erase(x); pos[y].insert(x);
        int firx,edx;
        if(pos[a[x]].empty()) firx=n+1, edx=0;
        else firx=*pos[a[x]].begin(), edx=*pos[a[x]].rbegin();
        if(firx!=fir[a[x]]){
            b[++m]={a[x],fir[a[x]],i,-1,0};
            b[++m]={a[x],fir[a[x]]=firx,i,1,0};
        }
        if(edx!=ed[a[x]]){
            b[++m]={a[x],ed[a[x]],i,-1,1};
            b[++m]={a[x],ed[a[x]]=edx,i,1,1};
        }

        int firy=*pos[y].begin(), edy=*pos[y].rbegin();
        if(firy!=fir[y]){
            b[++m]={y,fir[y],i,-1,0};
            b[++m]={y,fir[y]=firy,i,1,0};
        }
        if(edy!=ed[y]){
            b[++m]={y,ed[y],i,-1,1};
            b[++m]={y,ed[y]=edy,i,1,1};
        }
        a[x]=y;
    }
    cdq(1,m);
    FOR(i,0,Q){
        cout<<ans[i]<<endl;
        ans[i+1]+=ans[i];
    }
    return 0;
}
```
:::
