$O(n \log n)$，分类讨论应该比较少，给了图解。过了大样例和民间数据，如有错误请及时指出。

~~我尽量写的详细且易懂一点吧。~~

显然步数最少的策略是贪心地跳。双指针预处理 $l_i,r_i$ 表示向左向右跳一步最远能跳到哪个下标。如果跳不了则为 $i$。

先考虑判定 $(x,y)$ 是否合法。有这样一个刻画（如果你做过[这个题](https://www.luogu.com.cn/problem/AT_acl1_d)应该有印象）：

- 从左端点 $x$ 向右跳，每次走 $x \gets r_x$，最后一步跳到 $y$，得到一个下标集合 $px$，并升序排序。
- 从右端点 $y$ 向左跳，每次走 $y \gets l_y$，最后一步跳到 $x$，得到一个下标集合 $py$，并升序排序。
- 不难证明两个集合大小相同，记为 $m$。$(x,y)$ 合法当且仅当**所有 $1 \le j \le m$ 中恰有一组 $px_j,py_j$ 不同，且这两个值相差 $1$**。

证明基本等同于上面那个题。我先不写了qwq。

考虑枚举不同的位置为 $u-1,u$。这两条路径只有 $u-1,u$ 有了区分，所以其余位置走法是唯一的。由于 $x,y$ 是独立的，分别找到合法的 $x,y$ 个数，乘起来即可。

用一个图来说明 $x,y$ 的情况吧。这个图赛时画的不太好看qwq，之后有空我去换一个。

![图片挂了uwu](https://cdn.luogu.com.cn/upload/image_hosting/5si2cmur.webp)

解析一下那 $4$ 个 $y$ 是怎么来的吧。理解了应该就可以做了。

> $y_1$：要求为 $u < y_1 < r_u$ 且 $l_{y_1}=\textcolor{red}{u-1}$。
> 
> 因为 $l_{y_1}=u-1$，所以 $x$ 只能跳到 $u-1$ 或者 $u$，否则最后一步跳不过去。这之后 $x$ 只能一步跳到 $y_1$，条件成立。
> 
> 可以看做 $y_1$ 把 $u \to r_u$ 这个边截断了，同时必须取 $y_1$ 为右端点，而不能再走后面这个【连接】。后文以【**特殊截断**】称呼前面这个要求。

> $y_2$：要求为 $y_2=r_u$，且 $l_{y_2}=u-1$。可以类比 $y_1$。

> $y_3$：观察 $y_2,y_3$ 之间的边，恰好有 $r_{y_2}=y_3,l_{y_3}=y_2$。由于 $y_2$ 合法，$y_3$ 也合法。
>
> 只有 $r_a=b,l_b=a$ 这个结构可以保证路径唯一。后文以【**连接**】称呼这个结构。

> $y_4$：这里特别地把 $y_3$ 记录为 $v$。要求为 $v < y_4 < r_v$ 且 $l_{y_4}=\textcolor{red}{v}$。
>
> 要与 $y_1$ 那种区分的是，这里没有那个 $-1$。后文以【**一般截断**】称呼前面这个要求。

维护方式只考虑 $y$，另一侧基本一致。把这些 $y$ 全部提取出来，分为两类：

- 在 $u < y < r_u,l_y=u-1$ 时直接完成【特殊截断】，如 $y_1$。
- 从 $r_u$ 往右考虑，走了若干次【连接】（也可以不走），最终再接一个【一般截断】（也可以就停在某个 $r_j$ 上）。如 $y_2,y_3,y_4$。

前者可以单独算，而后者不难发现可以 DP，因为走一次【连接】就是一个子问题。

记 $f_i$ 表示，从 $i$ 向右跳并完成了【一般截断】（或者停在某个 $r_j$ 上）这个结构的结束点有多少。这里我们把 $i$ 自身算上。

可以倒序转移。转移为：

$$
\begin{cases}
f_i=1+\operatorname{cntL}(i+1,r_i-1,\textcolor{red}{i}) & l_{r_i} \neq i \\ 
f_i=1+\operatorname{cntL}(i+1,r_i-1,\textcolor{red}{i})+f_{r_i} & l_{r_i} = i \\ 
\end{cases}
$$

其中 $\operatorname{cntL}(a,b,c)$ 表示区间 $[a,b]$ 内 $l_i=c$ 的 $i$ 个数。可以用 `vector` 存下 $l_i=c$ 的 $i$ 的下标，查询用二分即可。

结束了！对于一个 $u$，合法的 $y$ 个数为：

$$
\begin{cases}
\operatorname{cntL}(u+1,r_u-1,\textcolor{red}{u-1}) & l_{r_u}\neq u-1\\
\operatorname{cntL}(u+1,r_u-1,\textcolor{red}{u-1})+f_{r_u} & l_{r_u}=u-1\\
\end{cases}
$$

实现很短，时间复杂度 $O(n \log n)$。

**upd：感谢 @[Milim](https://www.luogu.com.cn/user/964876) 指出我代码实现的错误。/bx。**

```cpp
#include <bits/stdc++.h>
using namespace std;
#define N 2000009
#define int long long
int n,d,x[N],l[N],r[N],f[N],g[N];
vector<int> p[N],q[N];
int uwu(vector<int> c,int x){
	int l = 0,r = c.size() - 1,ans = c.size();
	while(l <= r){
		int mid = (l + r) >> 1;
		if(c[mid] >= x) ans = mid,r = mid - 1;
		else l = mid + 1;
	}
	return ans;
}
int calc(vector<int> &c,int l,int r){ return l <= r ? uwu(c,r + 1) - uwu(c,l) : 0; }
signed main(){
	cin.tie(0); cout.tie(0); 
	ios::sync_with_stdio(0);
	int C,T;
	cin>>C>>T;
	while(T--){
		cin>>n>>d;
		for(int i = 1;i <= n;i++) cin>>x[i],p[i].clear(),q[i].clear();
		int pos = 1;
		for(int i = 1;i <= n;i++){
			while(pos < i && x[pos] < x[i] - d) pos++;
			l[i] = pos;
		}
		pos = n;
		for(int i = n;i >= 1;i--){
			while(pos > i && x[pos] > x[i] + d) pos--;
			r[i] = pos;
		}
		for(int i = 1;i <= n;i++){
			p[l[i]].push_back(i);
			q[r[i]].push_back(i);
		}
		for(int i = 1;i <= n;i++){
			if(r[l[i]] == i) f[i] = 1 + f[l[i]];
			else f[i] = 1;
			f[i] += calc(q[i],l[i] + 1,i - 1);
		}
		for(int i = n;i >= 1;i--){
			if(l[r[i]] == i) g[i] = 1 + g[r[i]];
			else g[i] = 1;
			g[i] += calc(p[i],i + 1,r[i] - 1);
		}
		int ans = 0;
		for(int i = 2;i < n - 1;i++){
			int a = (l[i] != i && r[l[i]] == i + 1 ? f[l[i]] : 0);
			int b = (r[i + 1] != i + 1 && l[r[i + 1]] == i ? g[r[i + 1]] : 0);
			int c = calc(q[i + 1],l[i] + 1,i - 1);
			int d = calc(p[i],i + 2,r[i + 1] - 1);
			// cout<<a<<" "<<b<<" "<<c<<" "<<d<<endl;
			ans += (a + c) * (b + d);
		}
		cout<<ans<<endl;
	}
}
```
