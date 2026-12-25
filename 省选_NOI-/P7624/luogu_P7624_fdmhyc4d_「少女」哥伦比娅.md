# [题目传送门](https://www.luogu.com.cn/problem/P7624)

# 思路：

先考虑如果已知环长 $length$，如何判断是否存在一组合法的方案使得限制满足。

考虑差分约束，先套路地断环成链，断开边 $n\to1$。设 $dis_i$ 表示从节点 $1$ 到节点 $i$ 的最短路长度，考虑差分约束：

- 对于相邻节点的限制，有

  $dis_i\le dis_{i+1}−1$

  $dis_n\le dis_1+length−1$

- 对于限制类型 $1$，有

  $dis_{s_i}\le dis_{t_i}−L_i$

  $dis_{s_i}\le dis_{t_i}+length−L_i$

- 对于限制类型 $2$，有

  $dis_{t_i}\le dis_{s_i}+L_i$

  $dis_{t_i}\le dis_{s_i}−length+L_i$

数据范围较小直接 Bellman-Ford 判负环即可。

在此基础上考虑如何求 $length$。对于某个不合法的 $length$，我们考察图中某个负环的情况：

- 负环的权值和 $s$ 可以表示成：$s = k\times length + \sum L_i \lt0$ 的形式。

- 保证保证至少有一种可能的方案，则 $k\not= 0$，否则没有合法的 $length$。

- 则我们可以通过调整 $length$ 的取值使得该负环消失。具体地，若 $k\gt0$ 则令 $length$ 增大，否则减小。

- 由于所有负环的权值和均可以表示成这种形式，则形成负环的原因是 $length$ 过大或过小，则最终 $length$ 的取值范围一定是一段连续区间。

于是我们考虑二分答案来确定 $length$ 的上界和下界，对所有枚举到的 $mid$ 都进行一次差分约束算法求负环，并按照上述方式进行调整即可。如果求得的上界过大，说明解有无穷种取值。

总复杂度 $O(nm\log L)$ 级别。

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e6+10;
const int INF=9e18;
int read(){
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-'){
            f=-1;
        }
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}
void write(int x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>9){
        write(x/10);
    }
    putchar(x%10+'0');
    return;
}
int n,m,mns,mxs,dis[N],pre[N],en,u[N],v[N],k[N],w[N],l,r;
void add(int uu,int vv,int kk,int ww){
    u[++en]=uu;
    v[en]=vv;
    k[en]=kk;
    w[en]=ww;
}
int check(int sm){
    for(int i=1;i<=n;i++){
        dis[i]=INF;
    }
    dis[1]=0;
    for(int j=1;j<=n;j++){ 
        for(int i=1;i<=en;i++){
            int uu=u[i],vv=v[i],kk=k[i],ww=w[i];
            if(dis[vv]>dis[uu]+kk*sm+ww){  
                dis[vv]=dis[uu]+kk*sm+ww; 
                pre[vv]=i;
            }   
        }   
    } 
    for(int i=1;i<=en;i++){  
        int uu=u[i],vv=v[i],kk=k[i],ww=w[i];
        if(dis[vv]>dis[uu]+kk*sm+ww){
            for(int i=1;i<=n;i++){
                uu=u[pre[uu]];
            } 
            int sk=k[pre[uu]];
            for(int yy=u[pre[uu]];yy!=uu;yy=u[pre[yy]]){
                sk+=k[pre[yy]];
            }
            return sk>0?1:-1;
        } 
    } 
    return 0;
}
signed main(){
    n=read();
    m=read();
    for(int i=1;i<n;i++){
        add(i+1,i,0,-1);
    }
    add(1,n,1,-1);
    for(int i=1,type,s,t,l;i<=m;i++){  
        type=read();
        s=read();
        t=read();
        l=read();
        if(type==1){
            if(s<t){
                add(t,s,0,-l);
            }else{
                add(t,s,1,-l);
            }
        }else{
            if(s<t){
                add(s,t,0,l);
            }else{
                add(s,t,-1,l);
            }
        } 
    }
    for(l=0,r=1e12;l<r;){  
        int mid=(l+r+1)>>1ll,ret=check(mid);
        if(ret==0){
            l=mid;
        }else if(ret==1){
            l=mid+1;
        }else{
            r=mid-1;
        }
    } 
    mxs=l;
    if(mxs>=1e12){  
        cout<<-1;
        return 0;
    } 
    for(l=0,r=1e12;l<r;){  
        int mid=(l+r)>>1ll,ret=check(mid);
        if(ret==0){
            r=mid;
        }else if(ret==1){
            l=mid+1;
        }else{
            r=mid-1;
        }
    } 
    mns=l;
    cout<<mxs-mns+1;
    return 0;
}
```

完结撒花~
