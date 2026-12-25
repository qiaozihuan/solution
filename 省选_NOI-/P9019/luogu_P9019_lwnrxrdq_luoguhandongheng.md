(2024NOV12th,Beg myself to think)

做不出来啊......

接下来的分析中，请你注意左端点 $l_1<l_2<\dots<l_N$ 和右端点 $r_1<r_2<\dots<r_N$。

### 第一问

首先可以发现，为使路径最短，一次跳跃中，我们一定能跳多远就跳多远。形式化地说，对于每个拖拉机 $i$，在与它相邻的拖拉机中一定有一个编号最大的 $f_i$，加入目的地为 $j$，在 $f_i < j$ 时我们一定选择从 $i$ 跳到 $f_i$。

考虑倍增地跳，记 $r_{i,j}$ 表示从 $i$ 向右跳 $2^j$ 步最远能跳到编号为 $r_{i,j}$ 的拖拉机上。有 $r_{i,0} \gets f_i$，$r_{i,j} \gets r_{r_{i,j-1},j-1}$。

这样我们就用 $O((N+Q)\log N)$ 的复杂度解决了第一问。

贴个代码好理解一点：

```cpp
void init(){//预处理
    for(int i=n;i>=1;--i){
        for(int j=1;(r[i][j]=r[r[i][j-1]][j-1]);++j);
    }
}
void query(int a,int b){
    int step=0;
    for(int j=D;j>=0;--j){
        if(r[a][j] && r[a][j]<b){//这里注意是小于
            step+=(1<<j);
            a=r[a][j];
        }   
    }
    step++;//这里要加一
    qw(step);putchar(' ');
	//第二问......
}
int main(){
    read(n,q);
    queue <pii> st;
    int cnt=0;
    for(int i=1;i<=2*n;++i){//处理输入，求每个拖拉机的左右端点
        char x;
        while((x=getchar())!='L' && x!='R');
        if(x=='R'){
            rge[st.front()[0]]={st.front()[1],i};
            st.pop();
        }
        else{
            st.push({++cnt,i});
        }
    }
    memset(minx,0x3f,sizeof(minx));
    for(int i=1;i<=n;++i){
        chmax(maxx[rge[i][0]],i);
        chmin(minx[rge[i][1]],i);
    }
    for(int i=1;i<=2*n;++i){
        chmax(maxx[i],maxx[i-1]);
        chmin(minx[2*n-i+1],minx[2*n-i+2]);
    }
    for(int i=1;i<=n;++i){
        char x;
        while((x=getchar())!='0' && x!='1');
        r[i][0]=(maxx[rge[i][1]] > i ? maxx[rge[i][1]] : 0); //求f_i
    }
    init();
    D=ceil(log2(n));
    while (q--){
        int u,v;
        read(u,v);
        query(u,v);
    }
    return 0;
}
```

### 第二问

什么样的拖拉机会在 $a\to b$ 的最短路径上呢？记 $dis(x,y)$ 表示 $x$ 到 $y$ 的最短跳跃次数。如果 $dis(a,x) + dis(x,b) =dis(a,b)$，那么 $x$ 就在 $a\to b$ 的最短路径上。

由于我们已经求出 $L=dis(a,b)$，如果令 $dis(a,x)=i$，那么 $dis(x,b)=L-i$。这实际上要求让 $a$ 向右跳 $i$ 步能到 $x$，让 $b$ 向左跳 $L-i$ 步也能到 $x$。记 $r'_{i,j}$ 表示 $i$ 向右跳 $j$ 步最远跳到哪里，$l'_{i,j}$ 表示 $i$ 向左跳 $j$ 步最远跳到哪里。下图中左端点为 $a$，右端点为 $b$，红点为 $r'_{a,i}$，蓝点为 $l'_{b,L-i}$。由于向右跳最远的点实际上就是编号最大的点，向左跳最远的点实际上就是编号最小的点。可以发现编号区间 $[l'_{b,L-i},r'_{a,i}]$ 内的点都一定可以 $i$ 步之内跳到 $a$，$L-i$ 步之内跳到 $b$。且这一区间不为空，因为 $r'_{a,i}$ 再跳 $L-i$ 步一定可以到 $b$。所以这一区间的点都在 $a\to b$ 的最短路径上。对关键点个数前缀和，那么这一区间内关键点的个数就是 $sum_{r'_{a,i}}-sum_{l'_{b,L-i}-1}$。

​![](https://cdn.luogu.com.cn/upload/image_hosting/6o019gfj.png)​

同时可以发现 $[l'_{b,L-i},r'_{a,i}]$ 与 $[l'_{b,L-i\pm 1},r'_{a,i \mp 1}]$ 之间没有交集。那么第二问的答案 $F(a,b)$ 就可以大胆求和一下。

$$
F(a,b)=\sum_{i=1}^{L-1} sum_{r'_{a,i}}-sum_{l'_{b,L-i}-1}
=\sum_{i=1}^{L-1} sum_{r'_{a,i}} - \sum_{i=1}^{L-1}sum_{l'_{b,L-i}-1} = \sum_{i=1}^{L-1} sum_{r'_{a,i}} - \sum_{i=1}^{L-1}sum_{l'_{b,i}-1}
$$

我们上面的分析都是一步一步跳的，实际上也可以像第一问一样倍增地跳。

首先像上面一样维护一下 $l_{i,j}$ 表示 $i$ 向左跳 $2^j$ 步最远跳到哪里。同时发现还要维护 $\sum\limits_{i=1}^{L-1}sum_{l'_{b,i}-1}$ 和 $\sum\limits_{i=1}^{L-1} sum_{r'_{a,i}}$。记 $cntl_{i,j}= \sum\limits_{x\in S_{i,j}}sum_{x-1}$ , $cntr_{i,j}= \sum\limits_{x\in T_{i,j}}sum_{x}$。其中 $S_{i,j} = \{l_{i,0},l_{l_{i,0},0} , \dots \}$ 共有 $2^j$ 个（实际上就是跳 $2^j$ 步的所有途径点），$T_{i,j}$ 同理。预处理的时候也维护这个即可。有：

 $cntl_{i,0} \gets sum_{l_{i,0}-1}$，$cntr_{i,0} \gets sum_{r_{i,0}}$，

$cntl_{i,j} \gets cntl_{i,j-1}+cntl_{l_{i,j-1},j-1}$，$cntr_{i,j} \gets cntr_{i,j-1}+cntr_{r_{i,j-1},j-1}$。

这样倍增跳的的时候顺便求出 $\sum\limits_{i=1}^{L-1}sum_{l'_{b,i}-1}$ 和 $\sum\limits_{i=1}^{L-1} sum_{r'_{a,i}}$ 就可以求出第二问了。

注意以上的分析没有考虑 $a$ 和 $b$ 本身是否为特殊点，这个要特判一下。

预处理复杂度 $O(N \log N)$，每次询问复杂度 $O(\log N)$，总时间复杂度 $O((N+Q) \log N)$，可以通过本题。

贴个代码。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define Tp template<typename T>
#define Ts template<typename T,typename... _T>
char buf[1<<20],*p1=buf,*p2=buf;
#define getchar() (p1==p2&&(p2=buf+fread(p1=buf,1,1<<20,stdin),p1==p2)?EOF:*p1++)
Tp void read(T& x){
    x=0;char c=getchar();bool f=0;
    for(;!isdigit(c);c=getchar())if(c=='-')f=1;
    for(;isdigit(c);c=getchar())x=(x<<1)+(x<<3)+(c^48);
    f&&(x=-x);
}
Ts void read(T& x,_T&... y){read(x),read(y...);}
Tp void qw(T x){
	if(x<0)x=-x,putchar('-');
	if(x/10)qw(x/10);
	putchar(x%10+48); 
}
typedef long long ll;
typedef array<int,2> pii;
const int N=2e5+5;
int l[N][20],r[N][20],n,q,maxx[N*2],minx[N*2],sum[N],cntl[N][20],cntr[N][20];
pii rge[N];
void chmax(int &a,int b){
    a=max(a,b);
}
void chmin(int &a,int b){
    a=min(a,b);
}
void init(){//预处理
    for(int i=1;i<=n;++i){
        for(int j=1;(l[i][j]=l[l[i][j-1]][j-1]);++j){
            cntl[i][j]=cntl[i][j-1]+cntl[l[i][j-1]][j-1];
        }
    }
    for(int i=n;i>=1;--i){
        for(int j=1;(r[i][j]=r[r[i][j-1]][j-1]);++j){
            cntr[i][j]=cntr[i][j-1]+cntr[r[i][j-1]][j-1];
        }
    }
}
int D;
void query(int a,int b){
    int step=0,ans=sum[a]-sum[a-1]+sum[b]-sum[b-1]/*加上a b*/,oria=a,orib=b;
    for(int j=D;j>=0;--j){
        if(r[a][j] && r[a][j]<b){
            step+=(1<<j);
            a=r[a][j];
        }   
    }
    step++;
    qw(step);putchar(' ');
    a=oria,b=orib;
    int d=ceil(log2(step));
    for(int j=d;j>=0;--j){
        if((1<<j)<=step-1){//注意求的是 \sum(1~L-1)，因此到 step-1 即可。
            step-=(1<<j);
            ans+=cntr[a][j]-cntl[b][j];
            a=r[a][j],b=l[b][j];//这里也得跟着跳
        }
    }
    qw(ans);putchar('\n');
}
int main(){
    read(n,q);
    queue <pii> st;
    int cnt=0;
    for(int i=1;i<=2*n;++i){
        char x;
        while((x=getchar())!='L' && x!='R');
        if(x=='R'){
            rge[st.front()[0]]={st.front()[1],i};
            st.pop();
        }
        else{
            st.push({++cnt,i});
        }
    }
    memset(minx,0x3f,sizeof(minx));
    for(int i=1;i<=n;++i){
        chmax(maxx[rge[i][0]],i);
        chmin(minx[rge[i][1]],i);
    }
    for(int i=1;i<=2*n;++i){
        chmax(maxx[i],maxx[i-1]);
        chmin(minx[2*n-i+1],minx[2*n-i+2]);
    }
    for(int i=1;i<=n;++i){
        char x;
        while((x=getchar())!='0' && x!='1');
        sum[i]=sum[i-1]+x-'0';
        r[i][0]=(maxx[rge[i][1]] > i ? maxx[rge[i][1]] : 0);
        l[i][0]=((minx[rge[i][0]]==minx[0] || minx[rge[i][0]]>=i) ? 0 : minx[rge[i][0]]);
        cntl[i][0]=sum[l[i][0]-1];
    }
    for(int i=1;i<=n;++i){
        cntr[i][0]=sum[r[i][0]];
    }
    init();
    D=ceil(log2(n));
    while (q--){
        int u,v;
        read(u,v);
        query(u,v);
    }
    return 0;
}

```
