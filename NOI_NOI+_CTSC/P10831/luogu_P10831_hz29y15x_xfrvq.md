记原图为 $G_{100,100}$。

注意到 $\binom52=\binom53=10$。用 $10$ 次询问可以高斯消元解出前 $5$ 个点连边。

::::info[不用高斯消元的 $60$ 分做法]
对于前 $5$ 个点，考虑枚举每条边 $2^{\binom52}$ 种情况暴力解方程。

接下来解 $G_{1,i\ge 6}$。对每个 $i$ 问 $(1,2,i),(2,3,i),(1,3,i)$，可以得到 $G_{1,i}+G_{2,i},G_{2,i}+G_{3,i},G_{1,i}+G_{3,i}$。$G_{1,i}$ 就解出来了。

最后解所有边。对于所有未解的 $(x,y)$ 问 $(1,x,y)$，减去 $G_{1,x}+G_{1,y}$ 即可。
::::

考虑增量法，不断往已解的点集添加 $6,\cdots,100$。现在加入 $i$，要知道 $G_{1\sim i-1,i}$。

一次询问 $(j\lt i,k\lt i,i)$ 可以确定 $G_{j,i}+G_{k,i}$。但这是一个 **01 加法**，有更多性质：

+ 若 $G_{j,i}+G_{k,i}=0$ 或 $2$，那么它们**相等且确定**。
+ 若 $G_{j,i}+G_{k,i}=1$，那么它们**相反**。

考虑把值相等的数缩起来，相反的数用扩展域并查集。维护不确定的数 $G_{j,i}$ 集合，每次询问会删掉其中 $1$ 或 $2$ 个元素。

每次随机从集合中取两个数询问，一次询问期望得到 $1.5$ 个答案，询问次数就对了。

特殊情况：集合大小为 $1$，需要用该元素与任意别的元素跑。集合为空且每个元素都未知，需要任意挑两个相同的元素跑确定其 $0/1$。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define rep(i,a,b) for(int i = (a);i <= (b);++i)

int query(int a,int b,int c){
	printf("? %d %d %d",a,b,c),cout << endl;
	int x;
	return scanf("%d",&x),x;
}

int G[105][105],fa[205],val[205];
mt19937 rnd(20081229);

int fnd(int x){ return x == fa[x] ? x : fa[x] = fnd(fa[x]); }

void sol5(array<int,5> a){
	int f[5][5][5],g[5][5];
	rep(i,0,4) rep(j,i + 1,4) rep(k,j + 1,4) f[i][j][k] = query(a[i],a[j],a[k]);
	rep(S,0,(1 << 10) - 1){
		int c = 0;
		rep(i,0,4) rep(j,i + 1,4) g[i][j] = S >> (c++) & 1;
		rep(i,0,4) rep(j,i + 1,4) rep(k,j + 1,4)
			if(f[i][j][k] != g[i][j] + g[i][k] + g[j][k]) goto fail;
		rep(i,0,4) rep(j,i + 1,4) G[a[i]][a[j]] = g[i][j];
		return;
		fail:;
	}
}

void get_graph(){
	memset(G,-1,sizeof G);
	sol5({1,2,3,4,5});
	rep(i,6,100){
		basic_string<int> P = {};
		iota(fa,fa + 205,0);
		rep(j,1,i - 1) P += j,val[j] = val[j + 100] = -1;
		while(P.size() > 1){
			int a = 0,b = 1,x = P[a],y = P[b];
			int t = query(x,y,i) - G[min(x,y)][max(x,y)];
			if(t == 1){
				fa[fnd(y)] = fnd(x + 100),fa[fnd(y + 100)] = fnd(x),P.erase(b,1);
			} else {
				val[fa[fnd(y)] = fnd(x)] = t / 2,val[fa[fnd(y + 100)] = fnd(x + 100)] = 1 - t / 2;
				if(a < b) swap(a,b);
				P.erase(a,1),P.erase(b,1);
			}
		}
		if(P.size() == 1){
			int x = P[0],y = x == 1 ? 2 : 1;
			int t = query(x,y,i) - G[min(x,y)][max(x,y)];
			if(t == 1){
				fa[fnd(x)] = fnd(y + 100),fa[fnd(x + 100)] = fnd(y);
			} else val[fa[fnd(x)] = fnd(y)] = t / 2,val[fa[fnd(x + 100)] = fnd(y + 100)] = 1 - t / 2;
		}
		if(val[fnd(1)] == -1)
			rep(j,1,i - 1) rep(k,j + 1,i - 1) if(fnd(j) == fnd(k)){
				int t = query(j,k,i) - G[j][k];
				val[fnd(j)] = t / 2,val[fnd(j)] = 1 - t / 2;
			}
		rep(j,1,i - 1) G[j][i] = val[fnd(j)];
	}
}

int main(){
	get_graph();
	puts("!");
	rep(i,1,100) rep(j,1,100){
		printf("%d",max(G[min(i,j)][max(i,j)],0));
		if(j == 100) puts("");
	}
    return 0;
}
```
