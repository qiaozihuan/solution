结论：存在 $a_i$ 当且仅当图上**所有** $f(x_i,y_i)$ 所形成的环异或和为 $0$。有解时，直接令 $a_i=f(x_i,y_i)$ 即可。证明见后。

### 代码实现

采用 [P4151](https://www.luogu.com.cn/problem/P4151) 的方法是可以的。

或者，如果学习过数学分析的话，可以证明所有环异或和为 $0$ 和有势场是等价的。钦定某一个点的势为 $0$，直接 `dfs` 一次计算出每个点的势，并最后检查一下是否满足每条边两边的势差为 $f(x_i,y_i)$ 即可。

----

By [Argon_Cube](https://www.luogu.com.cn/user/372983)：

简单来说就是，对于一个连通块随便选一个根 $r$ 拉出一个生成树，然后计算树上每个点 $u$ 到根路径的权值作为该点的点权 $b_u$。原图合法当且仅当对于图中的每条边，边两端的点权异或和等于边权。

显然如果边 $(u,v,w)$ 满足 $b_u\oplus b_v\neq w$ 那么直接选取环 $u\to r\to v\to u$ 就是一个异或和非 $0$ 的环。否则任意路径 $u\to v$ 的权值都是 $b_u\oplus b_v$，特别的环的权值一定是 $0$。

----

```cpp
#include<bits/stdc++.h>
#define N 1000009
using namespace std;
int n,m;
vector<int>to[N];
struct{
	int x,y,f;
}e[N];
int phi[N],vst[N];
void dfs(int x,int val){
    phi[x]=val;vst[x]=1;
    for(int abc=0;abc<to[x].size();abc++){
    	int i=to[x][abc],y=e[i].x^e[i].y^x;
    	if(!vst[y])dfs(y,val^e[i].f);
	}
}
int main(){
	//freopen("1-5.in","r",stdin);
	//freopen("1-5.out","w",stdout);
	scanf("%d%d",&n,&m);
	for(int i=1;i<=m;i++){
		scanf("%d%d%d",&e[i].x,&e[i].y,&e[i].f); 
		to[e[i].x].push_back(i);
		to[e[i].y].push_back(i);
	}
	for(int i=1;i<=n;i++){
		if(!vst[i])dfs(i,0);
	}
	for(int i=1;i<=m;i++)
		if((phi[e[i].x]^phi[e[i].y])!=e[i].f){
			cout<<"No"<<endl;
			return 0; 
		}
	cout<<"Yes"<<endl;
	for(int i=1;i<=m;i++)printf("%d ",e[i].f);
	return 0;
}

```

### 判断有解性的证明

用反证法，假设存在一个回路 $a_1,a_2,...,a_k$ 使得 $\bigoplus\limits_{i=1}^{k} f(a_i,a_{i+1})\neq 0$，则必然存在一位最高二进制位使得该异或值这一位为 $1$。

由于该位异或值为 $1$，则显然至少会存在一个 $i$ 使得 $f(a_i,a_{i+1})$ 这一位为 $1$，不妨 $f(a_n,a_1)$ 这一位为 $1$。而再考虑 $a_n$ 到 $a_1$ 沿着 $a_n$ 到 $a_{n-1}$ 到......到 $a_{1}$，此时路径的代价函数为 $\bigoplus\limits_{i=1}^{k-1} f(a_i,a_{i+1})$，而该值的这位二进制位为 $0$，比原本的 $f(a_n,a_1)$ 更小，矛盾。

因此所有回路均有异或和为 $0$。

### 构造正确性的证明

~~显然由数学分析知识，有势场为保守场，故路径的代价函数和路径无关，即刚好为 $a_i=f(x_i,y_i)$。~~

By [Argon_Cube](https://www.luogu.com.cn/user/372983)：显然 $u$ 到 $v$ 的任意两条路径都形成了一个环，又因为任意环异或和为 $0$ 所以这两条路径权值相等，所以从 $u_i$ 到 $v_i$ 的任意路径等价于边 $(u_i,v_i)$。

### 彩蛋

+ 为什么不是交互题？因为即使询问了所有的 $f(x,y)$ 后 $a_i$ 依然不是唯一的！

+ 如果你做过 [P4151](https://www.luogu.com.cn/problem/P4151) 的话，那么它的思路很可能并不会帮助你解决这道题。

+ 如何想到算法？考虑类似 Floyd 算法的松弛思想即可。
