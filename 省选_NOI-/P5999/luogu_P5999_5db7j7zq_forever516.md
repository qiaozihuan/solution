提供一个新的连续段 DP 写法（空间貌似是常规做法最优）。
# 题意
题目清晰，不再赘述。

# 做法
显然原序列上跳来跳去及其麻烦，套路的考虑插入顺序序列。他都叫这个名字了，显然可以让我们按顺序 DP。$s,t$ 显然在这个序列的起点和终点，中间插入若干数，要求增减性一直变化。

考虑这样一件事，增减性一直变化，当且仅当（$a_x$ 表示序列第 $x$ 个实际对应的插入值）：
$$\forall x ,a_{x-1}>a_x<a_{x+1}$$
或者：
$$\forall x ,a_{x-1}<a_x>a_{x+1}$$
这启示我们考虑将这些点视作山峰和山谷。不难想到设 $f_{p,q}$ 表示前 $i$ 个数，有 $p$ 个作为山峰，其中 $s,t$ 为山峰的数量为 $q$，序列的方案数。

考虑如果加入一个新的山谷，视作加入一个新的联通块。加入一个山峰，视作联通两个原本不联通的联通块（否则会成环）。

设 $e$ 表示当前已经处理过的端点总数，显然有 $i-p$ 个山谷（联通块数），$p-q$ 个中间山峰，这些中间山峰每个只会对应删掉一个联通块，所以总共剩下 $C$ 个联通块：
$$C=i-p-(p-q)=i-2p+q$$
这是不考虑 $s,t$ 的情况。如果考虑，则中间联通块实际数量为 $c2=C-e$。
### $x$ 作为山谷
$$f_{p,q}=f_{p,q}$$
加入的是新联通块，先不管。
### $x$ 作为山峰

这里需要特殊处理，如果 $x$ 为起点或终点中的一个，转移如下：
$$f_{p+1,q+1}=f_{p,q}\times 2c_2$$
含义是选一个中间联通块联通，可以联左边或右边，于是需要乘二。

否则转移如下：
$$f_{p+1,q}=f_{p,q}\times 4(c_2e+c_2(c_2-1))$$
含义是要么从两个中间山谷选，要么选一个中间的，选一个端点处，每个联通块都有两个方向，端点处只有一个方向，但是可以考虑选起点或者终点（同时选两个端点需要并且必须最后转移时特殊写）。

然而可以发现，这样统计会大量重复！具体而言，考虑每个中间点，它的左联通点可以被左右两边都连接，右联通点同理。但事实上这两个联通点是等效的，因此一个中间点就被重复统计了两次！端点处只有 1 条边，不会重复计数，所以最后需要除掉 $2^{n-2}$。

代码如下：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define DF(i,a,b) for(int i=(a);i>=(b);i--)
const int N=2e3+10,P=1e9+7;
int n,s,t,f[N][3],nf[N][3],ans=0;
void add(int&x,int y){x+=y;if(x>=P)x-=P;}
int fp(int x,int k){
    int res=1;
    for(;k;k>>=1,(x*=x)%=P)if(k&1)(res*=x)%=P;
    return res;
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>s>>t;
    if(s==t)return cout<<"0",0;
    f[0][0]=1;
    F(x,1,n){
        memset(nf,0,sizeof(nf));
        int e=(s<x)+(t<x),ok=(x==s||x==t);
        F(p,0,x-1){
            F(q,0,2){
                int v=f[p][q];
                if(!v)continue;
                int c2=x-1-2*p+q-e;
                if(c2<0)continue;
                add(nf[p][q],v);
                if(ok){
                    if(c2>0)add(nf[p+1][q+1],v*2*c2%P);
                    else if(x==n&&e==1)add(ans,v);
                }else{
                    if(c2>0)add(nf[p+1][q],v*(4*c2%P*(e+c2-1)%P)%P);
                    else if(x==n&&e==2)add(ans,v*e*(e-1)%P);
                }
            }
        }
        memcpy(f,nf,sizeof(f));
    }
    ans=ans*fp((P-P/2),n-2)%P;
    cout<<ans<<"\n";
    return 0;
}
```
