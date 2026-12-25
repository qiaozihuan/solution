因为答案是入侵者被消灭时的时间最大值，所以并不好用某个值之和计算。最大值最小，我们考虑二分答案。

假设现在二分到的时间是 $t$，那么我们的问题转化为判定 $t$ 时间内能否消灭所有入侵者。注意到一个入侵者被多枚**炮弹**打中是不优的；一枚**炮弹**最多打一个入侵者。联想到二分图，建立模型：

左部点是**炮弹**，具体的，可以用 $(i,j)$ 表示，意义为第 $i$ 座防御塔的第 $j$ 枚炮弹。右部点为入侵者。左右有连边表示 $t$ 时间内 $(i,j)$ 这枚炮弹可以打到这个入侵者。最大匹配等于 $m$ 即为合法。

设炮弹坐标 $a_i$，入侵者坐标 $b_k$，那么有连边当且仅当 $(i,j)$ 发射出去的时间加上炮弹飞的时间之和小于等于 $t$，也即：

$$j\times\dfrac{T_1}{60}+(j-1)\times T_2+\dfrac{dis(a_i,b_k)}{V}\le t$$

一个坑点是 $T_1$ 在题面中的单位是**秒**，需要转化成分钟。

可能有同学会有疑问：这种方式如何保证一座塔是一颗一颗炮弹打出去的，不会跳着打？因为假设我们允许跳着打，那么这种方案一定不优，在 $t$ 减小时会自动把跳着打的边删掉，强制让打出的炮弹连续（因为如果 $(i,j)$ 满足条件，那么 $(i,j-1),(i,j-2)\dots$ 也一定满足）。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define f(i,a,b) for(ll i=a;i<=b;i++)
#define wt int tt=d;while(tt--)
#define py puts("Yes")
#define pn puts("No")
#define fe(i,e) for(int i=0;i<e.size();i++)
#define vi vector<ll>
inline ll rd() {
	ll x=0,f=1;
	char c=getchar();
	while(!isdigit(c)){if(c=='-')f=-1;c=getchar();}
	while(isdigit(c))x=x*10+c-'0',c=getchar();
	return x*f;
}
#define d rd()
#define pb push_back
struct node{ll u,v,w,nx;}e[1000010];
ll hd[100010],cnt=1;
void add(ll u,ll v,ll w){e[++cnt]={u,v,w,hd[u]};hd[u]=cnt;}
void ad(ll u,ll v,ll w){add(u,v,w),add(v,u,0);}

ll de[100010],cur[100010];
ll dis[100010];
#define inf 0x3f3f3f3f
queue<ll>q;
ll nodes,S,T;
bool bfs(){
    while(!q.empty())q.pop();
    f(i,1,nodes)cur[i]=hd[i],de[i]=inf;de[S]=0;q.push(S);
    while(!q.empty()){
        ll u=q.front();q.pop();
        for(int i=hd[u];i;i=e[i].nx){
            ll v=e[i].v;if(e[i].w==0)continue;
            if(de[v]==inf){
                de[v]=de[u]+1;q.push(v);
                if(v==T)return 1;
            }
        }
    }return 0;
}
ll dfs(ll u,ll fl){
    if(u==T)return fl;
    ll res=0,k=0;
    for(int i=cur[u];i;i=e[i].nx){
        cur[u]=i;if(e[i].w==0)continue;
        ll v=e[i].v;if(de[v]==de[u]+1){
            k=dfs(v,min(fl,e[i].w));
            e[i].w-=k,e[i^1].w+=k;
            fl-=k,res+=k;
        }
    }return res;
}
ll n,m;
ll dinic(){
    ll res=0;
    while(bfs())res+=dfs(S,inf);
    return res;
}
void clear(){
    f(i,1,nodes)hd[i]=0;
    f(i,1,cnt)e[i]={0,0,0,0};
    cnt=1;
}
struct pnt{double x,y;}A[55],B[55];
double dist(pnt a,pnt b){return sqrt((a.x-b.x)*(a.x-b.x)+(a.y-b.y)*(a.y-b.y));}
double T1,T2,V;
ll id(ll i,ll j){return (i-1)*m+j;}
bool ch(double x){
    clear();
    f(i,1,n){
        ad(S,id(i,1),1);
        f(j,2,m)ad(S,id(i,j),1);
    }
    f(i,1,m)ad(i+n*m,T,1);
    // cout<<x<<endl;
    f(i,1,n)f(j,1,m){
        double t=dist(A[i],B[j])/V+T1;
        f(k,1,m){
            if(t<=x)ad(id(i,k),j+n*m,1);//,printf("(%lld,%lld) %lld\n",i,k,j);
            else break;
            t+=T1+T2;
        }
    }return dinic()==m;
}
int main(){
    n=d,m=d,T1=d,T2=d,V=d;T1/=60;
    f(i,1,m)B[i]={(double)d,(double)d};
    f(i,1,n)A[i]={(double)d,(double)d};
    S=n*m+m+1,T=nodes=S+1;
    double l=0,r=1000000;
    while(r-l>1e-6){
        double mid=(l+r)/2;
        if(ch(mid))r=mid;
        else l=mid;
    }printf("%.6lf",r);
    return 0;
}
```
