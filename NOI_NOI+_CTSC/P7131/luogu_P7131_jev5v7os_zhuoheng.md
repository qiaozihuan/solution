有意思的题目。           
题意很简单，区间函数复合和修改。          
一个很有意思的思路是从后往前面倒推，利用 $x$ 较小的性质。大概线段树加二分什么的实现把，我还不是很会。           

正解是线段树处理函数的合并。推一下式子，两个函数合并后一定可以写成 $\lfloor{\frac {x+c} a}\rfloor+b$ 的形式，细节可以看代码里合并的处理。             
而这个二元运算符是满足结合律的，可以用线段树维护。但是注意，它不满足交换律。    

可以发现还是没有做完，因为 $a$ 可以变得很大，无法表示。此时注意 $x$ 较小，那么若 $a$ 大于 $x$ 的最大取值，函数的取值就只有 $0,1$。只有在 $x\ge a-c$ 的情况下才取 $1$。           

考虑输入给定 $x$ 和左侧区间可能作为右侧 $x$ 的常数项 $b$。满足 $x\le10^6,b\le2\times 10^8$。所以我们的截断值应当至少为 $2\times 10^8+10^6+1$。

那么我们将 $a$ 变换为一个较小的数 $a'$然后同时变换 $c$ 就可以让二者均在可表示范围内。只需要保证符合原来$x\ge a-c$ 的条件即可，即 $x\ge a'-c'$。这里我们选取 $a'=10^9$。


---


说实话难度有点虚高。
```cpp
#include<bits/stdc++.h>
#define ll long long
#define pii pair<int,int>
#define pll pair<ll,ll>
#define e_b emplace_back
#define p_b push_back
#define fir first
#define sec second
#define gc getchar
#define ios ios::sync_with_stdio(0),cin.tie(0)
using namespace std;
const int N=2e5+5,mod=1e9+7,inf=1e9,A=1e9;
int n,m;
pll c[N];
struct node{
    ll c,a,b;//f(x)=floor(x+c/a)+b;
    node operator+(node R)const{
        node re;
        re.a=a*R.a;
        assert(re.a);
        ll k=b+R.c,d=(k%R.a)*a;
        re.b=R.b+k/R.a;
        re.c=c+d,re.b+=(re.c)/re.a;
        re.c%=re.a;
        if(re.a>=A)re.c=max(0ll,A-re.a+re.c),re.a=A;
        return re;
    }
}t[N<<2];
void pp(int p){t[p]=t[p<<1]+t[p<<1|1];}
void build(int p,int l,int r){
    if(l==r){t[p].c=0,t[p].a=c[l].fir,t[p].b=c[l].sec;return;}
    int mid=l+r>>1;
    build(p<<1,l,mid),build(p<<1|1,mid+1,r);
    pp(p);
}
void upd(int p,int l,int r,int x,pll k){
    if(l==r){t[p].c=0,t[p].a=k.fir,t[p].b=k.sec;return;}
    int mid=l+r>>1;
    if(x<=mid)upd(p<<1,l,mid,x,k);
    else upd(p<<1|1,mid+1,r,x,k);
    pp(p);
}
node query(int p,int l,int r,int x,int y){
    if(x<=l&&r<=y)return t[p];
    int mid=l+r>>1;node re,L,R;
    if(x<=mid)re=L=query(p<<1,l,mid,x,y);
    if(y>mid)re=R=query(p<<1|1,mid+1,r,x,y);
    if(x<=mid&&y>mid)re=L+R;
    return re;
}
void solve(){
    cin>>n>>m;
    for(int i=1;i<=n;i++)cin>>c[i].fir;
    for(int i=1;i<=n;i++)cin>>c[i].sec;
    build(1,1,n);
    while(m--){
        ll t;
        int x,y;pll k;
        char op;cin>>op;
        if(op=='m')cin>>x>>k.fir>>k.sec,upd(1,1,n,x,k);
        else{
            cin>>t>>x>>y;
            node tmp=query(1,1,n,x,y);
            t=(t+tmp.c)/tmp.a+tmp.b;
            cout<<t<<'\n';
        }
    }
}
signed main(){
    ios;solve();
}
```
