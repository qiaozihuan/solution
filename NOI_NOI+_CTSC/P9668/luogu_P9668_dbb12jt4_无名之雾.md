省选模拟赛 T3，场上口胡了一个可爱做法，发现都是矩阵做法，写一篇 tj 记录一下。

## soulution

首先我们先将题意进行转换。

我们先记前面的人为 A，后面的人为 B。

我们来定义一个序列 $x_i$

如果 A 走了 B 没走 则 $x_i=1$，若 B 走了 A 没走 则 $x_i=-1$，都没走则 $x_i=0$。

我们记录两个人之间的距离为 $1+s_i$，$s_1=1$ 则 $s_i=\max(s_{i-1}+x_i,0)$。

这样就将题面转换为询问 $s_i$ 的值了。

仔细贯彻不难发现 $s_i$ 相当于 $x_i$ 的最大后缀和。

一个简略的证明就是：

这个结论等价于在最大后缀和处 $s_i=1$。考虑使用反证法。

如果此时 $s_i>1$ 那么前面的所有位置的 $s_i$ 应该都不小于此处，否则此处就不是后缀最大值。因此开头的 $s_1>1$，与初始状态矛盾。

最大后缀和显然可以维护，所以我们只需要离散化一下。

回答的时候回答一下前缀信息和循环节加一下即可。

具体来说，我们会发现 $x_i$ 的值只会在 $k(a_j+b_j)+c\times a_j,j∈\{1,2\},c∈\{0,1\}$ 时发生改变。

因此只要把整个循环节离散化，然后先把修改转成差分，再求一遍前缀和求出 $x_i$，然后对每一段做前缀和，查询时先循环节，再拼前缀，再拼上不到一段的部分即可。

时间复杂度 $O(V+n\log V)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
inline int read(){
    int s=0,w=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')w=-1;ch=getchar();}
    while(ch>='0'&&ch<='9')s=s*10+ch-'0',ch=getchar();
    return s*w;
}
inline void out(int x){
    if(x==0){putchar('0');return;}
    int len=0,k1=x,c[10005];
    if(k1<0)k1=-k1,putchar('-');
    while(k1)c[len++]=k1%10+'0',k1/=10;
    while(len--)putchar(c[len]);
}
const int N=1e7+7;
int node[N],sum1[N],sum2[N],cnt;
struct element{
    int tot,sum,maxn;
    inline void clear(){tot=sum=maxn=0;}
    element operator *(const element &other) const{
        return {tot+other.tot,sum+other.sum,max(maxn+other.sum,other.maxn)};
    }
}val[N];
inline int gcd(int x,int y){
    if(!x||!y)
        return x|y;
    return x%y? gcd(y,x%y):y;
}
inline void update(int x,int w1,int w2){
    x=lower_bound(node+1,node+cnt+1,x)-node;
    sum1[x]+=w1;
    sum2[x]+=w2;
}
inline element pw(element a,int b){
    element res={0,0,(int)-1e18};
    while(b){
        if(b&1)res=res*a;
        b>>=1;a=a*a;
    }
    return res;
}
void solve(){
    // freopen("snow.in","r",stdin);
    // freopen("snow.out","w",stdout);
    int a0=read(),b0=read(),a1=read(),b1=read(),n=read();
    int c0=a0+b0,c1=a1+b1,len=c0/gcd(c0,c1)*c1;cnt=0;
    for(int i=0;i<len/c0;++i){
        node[++cnt]=i*c0;
        node[++cnt]=i*c0+a0;
    }
    for(int i=0;i<len/c1;++i){
        node[++cnt]=i*c1;
        node[++cnt]=i*c1+a1;
    }
    node[++cnt]=len;
    sort(node+1,node+cnt+1);
    cnt=unique(node+1,node+cnt+1)-node-1;
    for(int i=0;i<=cnt;++i)sum1[i]=sum2[i]=0;
    for(int i=0;i<len/c0;++i){
        update(i*c0,1,1);
        update(i*c0+a0,-1,-1);
    }
    for(int i=0;i<len/c1;++i){
        update(i*c1,0,-1);
        update(i*c1+a1,0,1);
    }
    for(int i=2;i<=cnt;++i){
        sum1[i]+=sum1[i-1];
        sum2[i]+=sum2[i-1];
    }
    val[0]={0,0,(int)-1e18};
    for(int i=1;i<cnt;++i)val[i]=val[i-1]*pw({sum1[i],sum2[i],1},node[i+1]-node[i]);
    while(n--){
        int t=read(),d=t/len,p;
        t%=len;
        element res=pw(val[cnt-1],d);
        p=upper_bound(node+1,node+cnt+1,t)-node-1;
        if(p>1)res=res*val[p-1];
        res=res*pw({sum1[p],sum2[p],1},t-node[p]);
        cout<<res.tot-max(res.sum,res.maxn)+1<<"\n";
    }
}
signed main(){
    int t=read();
    while(t--)solve();
    return 0;
}
```
