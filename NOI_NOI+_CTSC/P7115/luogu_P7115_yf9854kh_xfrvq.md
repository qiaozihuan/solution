分治都没用到，纯暴力做法优化竟然过了。最大点在 $57$ 万次操作以内。

## 40 分暴力做法

基本操作：给定 $\mathbf i,x$，利用空栈 $\mathbf o$，将满栈 $\mathbf i$ 中所有 $x$ 颜色球（设共有 $c$ 个）移到栈顶。

方法：
1. 启用另一个满栈 $\mathbf j$，将 $\mathbf j$ 中前 $c$ 个元素加入 $\mathbf o$。
2. 将 $\mathbf i$ 中元素不断弹出，将 $x$ 加入 $\mathbf j$，其余加入 $\mathbf o$。
3. 将分类后的 $\mathbf i$ 中元素重新放回 $\mathbf i$，还原 $\mathbf j$。

枚举 $x$，将所有 $x$ 放到对应栈顶，然后全部加入空栈。

此时出现 $x$ 的纯色满栈，再用剩下栈中空位腾出一个新的空栈（腾空栈时随便选一个栈，将其所有元素放到别的栈，成为空栈）。

现在答案正确，但最后两组 Subtask 操作次数分别为 $82$ 万，$109$ 万。估算操作次数为 $4nm+n(n+1)m$ 级别，仍需优化。

::::info[暴力代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

int n,m,a[55][405],tp[55],I[55];
vector<pair<int,int>> O;

void opt(int x,int y,int z = 1){
	if(!z) return;
	while(z--) O.emplace_back(x ? x : n + 1,y ? y : n + 1),a[y][++tp[y]] = a[x][tp[x]--];
}

void clr(int x,int c){
	int y = x == 1 ? 2 : 1,num = 0;
	for(int i = 1;i <= m;++i) num += a[I[x]][i] == c;
	opt(I[y],I[0],num);
	for(int i = m;i;--i) opt(I[x],a[I[x]][i] == c ? I[y] : I[0]);
	opt(I[0],I[x],m - num),opt(I[y],I[x],num),opt(I[0],I[y],num);
}

int main(){
	scanf("%d%d",&n,&m);
	for(int i = 1;i <= n;++i){
		tp[I[i] = i] = m;
		for(int j = 1;j <= m;++j) scanf("%d",a[i] + j);
	}
	for(int i = n;i >= 1;--i){
		for(int j = 1;j <= i;++j) clr(j,i);
		for(int j = 1;j <= i;++j) while(a[I[j]][tp[I[j]]] == i) opt(I[j],I[0]);
		for(int j = 1;j < i;++j)
			opt(I[i],I[j],min(m - tp[I[j]],tp[I[i]]));
		swap(I[i],I[0]);
	}
	printf("%llu\n",O.size());
	for(auto[x,y] : O) printf("%d %d\n",x,y);
	return 0;
}
```
::::

## 优化

+ 删 $x$ 的顺序没有影响。通过 $m,c_x$ 估算删去元素 $x$ 的操作次数，每次删操作次数最少的 $x$。
+ 设 $\mathbf i$ 中 $x$ 出现的最底位置为 $p$，“方法”第二步只将 $\mathbf i$ 中 $p\sim m$ 位置弹出就行。
+ “腾空栈”部分取最小的栈成为空栈。
+ **关键优化**：“基本操作”时，如果存在一个 $\mathbf j$ 使前 $c$ 个元素都非 $x$，那么不需要跑“方法”第 3 步。只需交换 $\mathbf{i,o}$ 并认为 $\mathbf i$ 中的 $x$ 都到达了栈顶即可。

我并不会证这个做法的复杂度，大概是上述暴力但有 $\dfrac 12$ 左右的常数。最后操作次数跟正解相当。

```cpp
#include<bits/stdc++.h>
using namespace std;

#define rep(i,a,b) for(int i = (a);i <= (b);++i)
#define Rep(i,a,b) for(int i = (a);i >= (b);--i)

const int N = 405;

int _,n,m,a[N][N],b[N],tp[N],I[N],cnt[N];
bool vis[N];
vector<pair<int,int>> O;

void ops(int x,int y,int z = 1){
	if(!z || x == y) return;
	while(z--) O.emplace_back(x ? x : _ + 1,y ? y : _ + 1),a[y][++tp[y]] = a[x][tp[x]--];
}

void clr(int x,int c){
	int num = 0,pos = m + 1;
	Rep(i,m,1) if(a[I[x]][i] == c) ++num,pos = i; 
	if(!num) return;
	rep(j,1,n) if(j != x){
		bool f = 1;
		rep(k,1,num) f &= a[I[j]][tp[I[j]] - k + 1] != c;
		if(f){
			ops(I[j],I[0],num);
			Rep(i,m,pos) ops(I[x],a[I[x]][i] == c ? I[j] : I[0]);
			if(tp[I[0]] <= tp[I[x]]) ops(I[0],I[x],tp[I[0]]);
			else ops(I[x],I[0],tp[I[x]]),swap(I[0],I[x]);
			return;
		}
	}
	int y = x == 1 ? 2 : 1;
	ops(I[y],I[0],num);
	Rep(i,m,pos) ops(I[x],a[I[x]][i] == c ? I[y] : I[0]);
	ops(I[0],I[x],(m - pos + 1) - num),ops(I[y],I[x],num);
	ops(I[0],I[y],num);
}

int main(){
	scanf("%d%d",&n,&m),_ = n;
	rep(i,1,n){
		tp[I[i] = i] = m;
		rep(j,1,m) scanf("%d",a[i] + j);
	}
	for(;n >= 1;--n){
		int c = 0,S = 2e9;
		rep(d,1,_) if(!vis[d]){
			int T = 0,s = m;
			rep(j,1,n){
				int q = 0,p = m + 1;
				Rep(k,m,1) if(a[I[j]][k] == d) ++q,p = k;
				T += 2 * (m - p + q + 1),b[j] = m - q;
			}
			rep(j,1,n) s = min(s,b[I[j]]);
			T += s;
			if(T <= S) S = T,c = d;
		}
		vis[c] = 1;
		rep(j,1,n) clr(j,c);
		rep(j,1,n) while(a[I[j]][tp[I[j]]] == c) ops(I[j],I[0]);
		int p = 0,s = m;
		rep(j,1,n) if(tp[I[j]] < s) s = tp[I[p = j]];
		rep(j,1,n) if(p != j) ops(I[p],I[j],min(m - tp[I[j]],tp[I[p]]));
		swap(I[p],I[0]),swap(I[p],I[n]);
	}
	printf("%llu\n",O.size());
	for(auto[x,y] : O) printf("%d %d\n",x,y);
	return 0;
}
```
