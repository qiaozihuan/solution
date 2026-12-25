[Problem Link](https://www.luogu.com.cn/problem/P9001)

**题目大意**

> 给定 $m$ 个容量至多为 $2$ 的栈，里面有 $1\sim n$ 各两个，每次操作可以把一个栈的栈顶向放进另一个栈，如果新的栈大小为 $2$，要求栈中两元素相同。
> 
> 请在用最少的操作次数使得所有同色元素都在同一个栈内，给出构造。
> 
> 数据范围：$n\le m\le 2\times 10^5$。

**思路分析**

对于一个栈中如果 $u$ 在 $v$ 上面，那么连边 $u\to v$。

把所有边看成无向的，每个点入度 $\le 2$，一定是若干链和环。

对于一条链 $a_1-a_2-\cdots-a_k$，如果有 $a_1\to a_2$，那么直接可以把两个 $a_1$ 叠在一起。

不断操作，停止时这条链一定有形如 $x\gets y\to a_p\to a_{p+1}\to\cdots\to a_k$ 的结构（从右往左找到第一个 $\gets$），此时两个 $y$ 都在栈顶，把两个 $y$ 都移动到一个空栈中，然后分成两个链接着做。

我们发现只有处理 $y$ 时会有一次额外操作，而这样操作一次后会消耗两条边，因此这部分额外花费不超过 $0.5n$。

然后考虑环，还是找一个 $x\to y\to z$ 的结构，然后就能把环拆成链，分析同上。

如果不存在这样的结构，那么环一定是顺序的，任取一个 $x$，把其中一个 $x$ 移到空栈。环又变成了链。

这一部分每个环只需要一次操作后就变成有序链，每个环大小 $\ge 2$，且每个环只有一次额外贡献，花费也不超过 $0.5n$。

可以看出总次数 $\le 1.5n$，容易证明这个过程取到操作次数的最小值。

然后分析一下每种操作的优先级，我们应该按照对空栈数量的贡献情况进行分析。

- 优先级最高的应该是把两个大小为一的同色栈合并起来，这种操作不额外占用空栈，且产生一个新的空栈。
- 优先级次高的应该是把一个大小为一的栈和另一个栈顶合并，这种操作不额外占用空栈。
- 优先级第三的应该是把一条链中的 $x\gets y\to a_p\to\cdots\to a_k$ 结构分解掉，我们把两个 $y$ 放进空栈，然后 $a_p\sim a_k$ 的还原不需要额外占用栈，会暂时占用一个空栈，最终不会改变总空栈数。
- 优先级第四高的应该是把顺序环拆开，暂时占用一个空栈，最终不会改变总空栈数。
- 优先级最低的就是把环中 $y\gets x\to z$ 的结构拆开，会占一个栈不还。

事实上两种环可以反过来考虑，因为顺序环还原不改变空栈情况，只需要给一个空栈即可，如果 $n<m$ 且其他环都能还原，一定可以，反之一定不行。

用一些 `std::set` 维护这个过程。


时间复杂度 $\mathcal O(m\log m)$。

**代码呈现**

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=2e5+5;
int n,m,a[MAXN][2],b[MAXN][2],hd[MAXN],w[MAXN];
set <int> e,f[10];
vector <array<int,2>> wys;
int typ(int x,int o) {
	//0:size=1, 1:bottom, 2:top 
	if(hd[o]==1) return 0;
	return 1+(x==a[o][1]);
}
int typ(int x) {
	//state of a color
	if(b[x][0]==b[x][1]) return 9;
	int c=typ(x,b[x][0]),d=typ(x,b[x][1]);
	if(c>d) swap(b[x][0],b[x][1]),swap(c,d);
	return c*3+d;
}
void del(int x) {
	if(~w[x]) f[w[x]].erase(x),w[x]=-1;
}
void ins(int x) {
	if(w[x]==-1) f[w[x]=typ(x)].insert(x);
}
void opr(int x,int y) {
	wys.push_back({x,y});
	if(!hd[x]) e.erase(x);
	if(!hd[y]) e.erase(y);
	for(int i=0;i<hd[x];++i) del(a[x][i]);
	for(int i=0;i<hd[y];++i) del(a[y][i]);
	int c=a[x][hd[x]-1];
	b[c][b[c][1]==x]=y;
	a[y][hd[y]++]=c;
	a[x][--hd[x]]=0;
	for(int i=0;i<hd[x];++i) ins(a[x][i]);
	for(int i=0;i<hd[y];++i) ins(a[y][i]);
	if(!hd[x]) e.insert(x);
	if(!hd[y]) e.insert(y);
}
signed main() {
	ios::sync_with_stdio(false);
	cin>>n>>m;
	for(int i=1;i<=m;++i) {
		cin>>a[i][0]>>a[i][1];
		hd[i]=!!a[i][0]+!!a[i][1];
		for(int j=0;j<hd[i];++j) {
			b[a[i][j]][!!b[a[i][j]][0]]=i;
		}
		if(!hd[i]) e.insert(i);
	}
	for(int i=1;i<=n;++i) f[w[i]=typ(i)].insert(i);
	while(true) {
		if(f[0].size()) {
			//trivial case 
			int x=*f[0].begin();
			opr(b[x][1],b[x][0]);
			continue;
		}
		if(f[2].size()) {
			//head/tail of chain
			int x=*f[2].begin();
			opr(b[x][1],b[x][0]);
			continue;
		}
		if(e.empty()) break;
		int o=*e.begin();
		if(f[1].size()) {
			//cut the left most x<-y->? in chain
			int x=*f[1].begin(),y=a[b[x][1]][1];
			while(w[y]!=8) x=y,y=a[b[x][0]][1];
			int s=b[y][0],t=b[y][1];
			opr(s,o),opr(t,o); continue;
		}
		if(f[8].size()) {
			//cut a ?<-x->? in cycle
			int x=*f[8].begin(),s=b[x][0],t=b[x][1];
			opr(s,o),opr(t,o); continue;
		}
		if(f[5].size()) {
			//cut any ?<-x<-? in cycle 
			int x=*f[5].begin();
			opr(b[x][1],o);
		} else break;
	}
	bool ok=1;
	for(int i=1;i<=m;++i) ok&=(!hd[i]||(hd[i]==2&&a[i][0]==a[i][1]));
	if(!ok) cout<<"-1\n";
	else {
		cout<<(int)wys.size()<<"\n";
		for(auto z:wys) cout<<z[0]<<" "<<z[1]<<"\n";
	}
	return 0;
}

```
