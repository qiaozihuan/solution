标签有李超树，那自然是不能用李超树的（~~不会李超树~~）。

容易发现 $ a_i+a_j = a_{gcd(i,j)} +a_{lcm(i,j)} $ 。

证明很简单，因为都是 $ i,j $ 的质因子的贡献都会算两遍，只是一个的质因子的贡献都只会算一遍。

所以 $ \frac{m_j}{a_{gcd(w_i,w_j)}+a_{lcm(w_i,w_j)}} + k = \frac{m_j}{a_{w_j}+a_{w_i}} + k $ 。

令 $ a_i \gets a_{w_i} $ ,那么原式即为 $ \frac{m_j}{a_j+a_i}+k $ 。

考虑 $ \frac{m_j}{a_i+a_j} $ 的几何意义，是在平面上点 $ (a_j,m_j) $ 与点 $ (-a_i,0) $ 的斜率，显然使得斜率最大的这个点 $ (a_j,m_j) $ 在上凸包上，可以用cdq分治维护，且容易发现凸包上的决策在 $ -a_i $ 有序的情况下是单调的，可以双指针找最优决策点，时间复杂度为 $ n\log{n} $ 。

要注意的点是，维护凸包不能使用向量叉积，手算一下发现会爆，而且这题比较卡精度（对于我的做法来说），所以我们双指针过后不只对当前这个点取贡献，还要对前后 $ 2 $ 个点取贡献，就可以通过（~~颇有乱搞意味~~）。

代码：

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long LL;
typedef long double db;
typedef pair<int,int> pii;
const int N=2e5+10;
const db inf=1e18,eps=1e-8;
int cnt,p[N],vis[N];
int n,a[N];
db v,f[N];
int A[N],B[N];
void oula(){
    for(int i=2;i<N;i++){
        if(!vis[i]) p[++cnt]=i;
        for(int j=1;j<=cnt && 1LL*i*p[j]<N;j++){
            vis[i*p[j]]=1;
            if(i%p[j]==0) break;
        }
    }
}
void read(){
    cin>>n>>f[1]>>v;
    for(int i=1;i<=n;i++){
        int w,limw;
        cin>>w; limw=w;
        a[i]=0;
        for(int j=1;j<=cnt && 1LL*p[j]*p[j]<=limw;j++){
            if(w%p[j]==0) a[i]+=p[j];
            while(w%p[j]==0) w/=p[j];
        }
        if(w!=1) a[i]+=w;
    }
    for(int i=1;i<=n;i++) A[i]=i;
}
struct node{
    db x,y;
    node(db xx=0,db yy=0){x=xx; y=yy;}
    node operator + (const node &E) const {
        return node(x+E.x,y+E.y);
    }
    node operator - (const node &E) const {
        return node(x-E.x,y-E.y);
    }
    db operator * (const node &E) const {
        return x*E.y-y*E.x;
    }
};
db slope(node a,node b){
    if(a.x==b.x){
        if(a.y<b.y) return inf;
        else return -inf;
    }
    return (a.y-b.y)/(a.x-b.x);
}
int top;
node st[N];
bool cmp(int i,int j){
    if(a[i]<a[j]) return 1;
    if(a[i]>a[j]) return 0;
    return (f[i]<f[j]);
}
void sol(int l,int r){
    if(l==r) return ;
    int mid=(l+r)>>1,i,j;
    sol(l,mid);
    top=0;
    for(int k=l;k<=mid;k++){
        i=A[k];
        node p=node(a[i],f[i]);
        while(top>1 && slope(st[top-1],p)-slope(st[top-1],st[top])>eps) top--;
        st[++top]=p;
    }
    j=1;
    for(int k=mid+1;k<=r;k++){
        i=A[k];
        node p=node(-a[i],0);
        while(j<top && slope(st[j+1],p)-slope(st[j],p)>eps) j++;
        f[i]=max(f[i],slope(p,st[j])+v);
        if(j+1<=top) f[i]=max(f[i],slope(p,st[j+1])+v);
        if(j+2<=top) f[i]=max(f[i],slope(p,st[j+2])+v);
        if(j-1>=1) f[i]=max(f[i],slope(p,st[j-1])+v);
        if(j-2>=1) f[i]=max(f[i],slope(p,st[j-2])+v);
    }
    sol(mid+1,r);
    i=l; j=mid+1;
    for(int k=l;k<=r;k++){
        if(j==r+1 || (i!=mid+1 && cmp(A[i],A[j]))) B[k]=A[i++];
        else B[k]=A[j++];
    }
    for(int k=l;k<=r;k++) A[k]=B[k];
}
void out(){
    db ans=0;
    for(int i=1;i<=n;i++){
        ans+=f[i];
    }
    cout<<fixed<<setprecision(7)<<ans<<'\n';
}
int main(){
    ios::sync_with_stdio(false);
    std::cin.tie(0);
    std::cout.tie(0);
    freopen("nzq.in","r",stdin);
    freopen("nzq.out","w",stdout);
    oula();
    read();
    sol(1,n);
    out();
    cerr<<1.0*clock()/CLOCKS_PER_SEC<<'\n';
    return 0;
}
```
