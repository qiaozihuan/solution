## 思路
  比较自然地想到树上动规，转移方程：$dp_v=\min\limits_{u\in\text{anc}(v)}\big[dp_u+p_v\times(dep_v-dep_u)+q_v\big] =p_v\times dep_v+q_v+\min\limits_{u\in\text{anc}(v)}(dp_u-p_v\times dep_u)$ 根据这个形式和题目中 $\forall dep_i<dep_j,p_i<p_j$ 的条件容易想到斜率优化 $(b=dp_u , k=-dep_u , x=p_v)$ ，然后用单调队列维护直线即可。  
## 代码
还是比较好实现的，不过因为是树上的，所以要回溯直线在单调队列中的状态。比一般斜率优化要多做的事：记录进入一个点之前的队尾，记录被新加入直线的位置以及它的斜率与截距，然后回溯时将这些东西还原。
具体实现见代码。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=1e6+5;
template<typename T>
inline void read(T &x){
    x=0;int f=1;char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-')f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x=(x<<3)+(x<<1)+ch-'0';
        ch=getchar();
    }
    x*=f;
}
int n;
int fa[N],w[N],p[N],q[N];
int head[N],nxt[N];
ll d[N],dp[N];
struct Line{
    ll k,b;
};
Line line[N],sv[N];
int top;
int ot[N],ps[N];
int stk[N],sp;

inline ll v(Line a,ll X){
    return a.k*X+a.b;
}
int fd(ll X){
    int l=0,r=top-1;
    while(l<r){
        int m=(l+r)>>1;
        if(v(line[m],X)<=v(line[m+1],X)) r=m;
        else l=m+1;
    }
    return l;
}
void add(int u){
    Line c=(Line){-d[u],dp[u]};
    ot[u]=top;ps[u]=-1;
    while(top>0&&line[top-1].k==c.k){
        if(line[top-1].b<=c.b)return;
        top--;
    }
    while(top>=2){
        Line a=line[top-2],b=line[top-1];
        if((b.b-a.b)*(b.k-c.k)>=(c.b-b.b)*(a.k-b.k)) top--;
        else break;
    }
    ps[u]=top;sv[u]=line[top];
    line[top++]=c;
}
int main(){
    read(n);
    for(int i=2;i<=n;i++){
        read(fa[i]),read(w[i]),read(p[i]),read(q[i]);
        nxt[i]=head[fa[i]];head[fa[i]]=i;
    }
    stk[++sp]=1;
    while(sp){
        int u=stk[sp--];
        if(u>0){
            if(u==1) dp[1]=0;
            else{
                int j=fd(p[u]);
                dp[u]=q[u]+1LL*p[u]*d[u]+v(line[j],p[u]);
            }
            add(u);
            stk[++sp]=-u;
            for(int e=head[u];e;e=nxt[e]){
                d[e]=d[u]+w[e];
                stk[++sp]=e;
            }
        }else{
            u=-u;
            if(ps[u]>=0) line[ps[u]]=sv[u];
            top=ot[u];
        }
    }
    for(int i=2;i<=n;i++) printf("%lld\n",dp[i]);
    return 0;
}
```
