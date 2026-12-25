# 题解：[P4865 Samcompu Loves Water](https://www.luogu.com.cn/problem/P4865)

> 本题解使用的是离线算法和并查集。

### 题目大意

给你一棵带边权的无根树，查询 $T$ 次，第 $i$ 询问：

+ 求出满足两点 $i$，$j$ 的简单路径经过的边的权值严格小于 $tim_i$ 且不经过边 $K_i$ 的点对数（$i\neq j$）。

### 思路

对于动态加点、实时求联通点对数的题我们都可以用**并查集**维护，~~再看一眼标签~~，再看题目在求**联通点对数**就自然想到并查集。可是并查集无法删边。注意到数据保证不同的 $K_i$ 最多只有 $10^3$ 个，于是我们可以想到可以离线下来，对每一个 $K_i$ 的值来解。对于一样的 $K_i$ 的值，我们可以将它们按 $tim_i$ 来排序，我们发现这样可以不用删边，只用添加不用删的边，就可以用并查集来维护。

### C++ 代码

提醒一声**严禁复制粘贴代码，代码仅供参考。**

:::success[AC Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int OUT_BUF_SIZE=1<<21;
char out_buf[OUT_BUF_SIZE];
char *out_p=out_buf;
inline int read(){
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-')f*=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x=(x<<1)+(x<<3)+(ch^48);
        ch=getchar();
    }
    return x*f;
}
inline void flush(){
    fwrite(out_buf,1,out_p-out_buf,stdout);
    out_p=out_buf;
}
inline void put_char(char c){
    if(out_p>=out_buf+OUT_BUF_SIZE)flush();
    *out_p++=c;
}
inline void write_unsigned(unsigned int num) {
    if(num==0){
        put_char('0');
        return;
    }
    char tmp[20];
    int cnt=0;
    while(num>0){
        tmp[cnt++]=(num%10)^48;
        num/=10;
    }
    while(cnt>0){
        put_char(tmp[--cnt]);
    }
}
inline void write(int num) {
    if(num<0){
        put_char('-');
        write_unsigned((unsigned int)(-num));
    }else{
        write_unsigned((unsigned int)num);
    }
    put_char('\n');
}
#define rep(i,s,t) for(register int i=s;i<=t;i++)
#define bep(i,s,t) for(register int i=s;i>=t;i--)
#define MAXN 10005
#define int long long
struct Edge{
	int x,y,w,id;
	friend bool operator<(const Edge a,const Edge b){
		return a.w<b.w;
	}
};
struct Question{
	int w,k,id;
	friend bool operator<(const Question a,const Question b){
		return a.k<b.k||(a.k==b.k&&a.w<b.w);
	}
};
struct Union{
	int fa[MAXN],sz[MAXN],ans;
	void init(int n){
		rep(i,1,n)fa[i]=i,sz[i]=1;
		ans=0;
	}
	int find(int x){
		return(x==fa[x]?x:fa[x]=find(fa[x]));
	}
	bool is(Edge e,Question q){
		return find(e.x)==find(e.y)&&e.w>q.w;
	}
	void add(Edge e,Question q){
		if(!is(e,q)&&e.id!=q.k)fa[find(e.y)]=find(e.x),ans+=2*sz[find(e.x)]*sz[find(e.y)],sz[find(e.x)]+=sz[find(e.y)],sz[find(e.y)]=0;
	}
};
Edge g[MAXN];
Question q[MAXN];
Union a;
int t,n,ans[MAXN];
signed main(){
	t=read(),n=read();
	rep(i,1,n-1)g[i].x=read(),g[i].y=read(),g[i].w=read(),g[i].id=i;
	rep(i,1,t)q[i].w=read(),q[i].k=read(),q[i].id=i;
	sort(g+1,g+n);
	sort(q+1,q+t+1);
	int pre=0,to=1;
	rep(i,1,t){
		if(pre!=q[i].k)a.init(n),to=1,pre=q[i].k;
		while(g[to].w<q[i].w){
			a.add(g[to],q[i]);
			to++; 
		}
		ans[q[i].id]=a.ans;
	}
	rep(i,1,t)write(ans[i]);
	flush();
    return 0;
}
```

> 注意，对每一个 $K_i$ 的值求解前一定要初始化，$add$ 函数一定顺序不要搞错，我就是这么被卡半小时。
:::

话说 Samcompu 有那么多“水”资源。~~可不可以分我一点？~~
