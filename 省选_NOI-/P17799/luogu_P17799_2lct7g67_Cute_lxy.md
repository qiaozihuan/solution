## [P17799 [CXOI R7-C] 晴天](https://www.luogu.com.cn/problem/P17799)

暴力建图是 $O(n^2)$ 的，没法做，所以我们考虑寻找最短路的特殊性质。

先不考虑修改，首先注意到，往一个方向是不能连续走的。原因很简单，假设当前位置是左括号，则往右走一步只能到右括号，而右括号是不能继续向右走的。

于是从 $x$ 走到 $y$（假设 $x<y$），只能分为下面几种情况：

### I. $x$ 是左括号，$y$ 是右括号

$x$ 只能往右走，并且最多走一步。又因为 $y$ 是右括号，我们不能走到 $y$ 后面的某个位置再走回去。

所以这种情况下，如果 $[x,y]$ 是合法括号序列，那答案就是 $1$，否则无解。

### II. $x$ 是左括号，$y$ 也是左括号

$x$ 还是只能向右走，但因为 $y$ 是左括号，我们不能一步走到 $y$ 的位置。

所以考虑折返，我们先找到一个右括号位置 $z\in [y+1, n]$，使得 $[y,z]$ 和 $[x,z]$ 两个子串都是匹配的。那我们就可以 $x\to z \to y$ 两步走到。如果能找到满足条件的 $z$，那答案就是 $2$，否则无解。

### III. $x$ 是右括号，$y$ 也是右括号

跟第二种情况同理，我们要找到一个 $z\in[1,x-1]$ 使 $[z,x],[z,y]$ 都匹配，如果找到了答案就是 $2$，否则无解。

### IV. $x$ 是右括号，$y$ 是左括号

这时我们要找到两个中转点 $a,b\,\,(a<x,b>y)$，其中 $a$ 是左括号，$b$ 是右括号，使得 $[a,x],[a,b],[b,y]$ 都匹配，然后按 $x\to a\to b\to y$ 的方式走，如果找到了答案为 $3$，否则无解。

于是我们解决了最短路问题，接下来的难点是怎么维护上面的所有操作，同时要支持区间翻牌。

### 问题 1：如何快速判断子串 $[l,r]$ 是否为合法括号序列

题目其实已经给过提示了。看题目对“合法括号匹配序列”的定义：“合法括号序列指左右括号数量相等，且该序列的任意前缀中左括号数量不少于右括号数量的括号序列”。

于是我们给左括号赋权值 $1$，右括号赋权值 $-1$，把它存进数组 $a$ 里，然后求 $a$ 的前缀和数组 $s$。

那么 $[l,r]$ 合法就等价于 $\min\limits_{i=l}^r\{s_i\}\ge s_{l-1}$ 且 $s_r=s_{l-1}$，需要区间最小值，用线段树维护 $s$ 数组即可。

### 问题 2：如何找到情况 II、III、IV 中的中转点

下面都以情况 II 为例进行说明，情况 III、IV 同理即可。

首先，我们不用找到中转点具体在哪，只需判断存在性即可。

由于 $[y,z]$ 被 $[x,z]$ 包含，所以我们可以把 $[x,z]$ 分成两部分 $[x,y-1],[y,z]$。

由合法括号序列的“拼接性”，我们只需要求存在 $z$ 使 $[x,y-1],[y,z]$ 都匹配就行了。

而 $[x,y-1]$ 是已经确定的区间，可直接用问题 1 的方法判断，现在只需找 $y$ 后面有没有和它匹配的右括号即可，进入问题 3。

### 问题 3：如何判断左括号位置 $x$ 是否存在和它匹配的右括号

问题等价于能否找到 $y\in[x+1,n]$ 使得 $\min\limits_{i=x}^y\{s_i\}\ge s_{l-1}$（条件 1）且 $s_y=s_{x-1}$（条件 2）。

观察一下不难发现，因为 $x$ 已经被确定为左括号了，所以如果存在 $y$ 使条件 2 满足，则一定存在 $y$ 使条件 1 满足，于是只考虑条件 2 即可。

然而条件 2 处理起来也是困难的，不过注意到 $s$ 数组有个性质：$\forall i,|s_i-s_{i-1}|=1$，所以只要 $(\min\limits_{i=x+1}^n s_i)\le s_{x-1}$ 就能保证存在位置 $y$ 使 $s_y=s_{x-1}$。

这还是个区间最值，依然用线段树维护 $s_i$。

判断右括号有没有和它匹配的左括号同理。

把问题 2 和问题 3 综合起来，得到询问的解法：

+ 情况 I，判断 $[x,y]$ 是否合法即可。如果匹配则答案为 $1$，否则无解。
+ 情况 II，判断 $[x,y-1]$ 是否合法，并且判断左括号 $y$ 是否匹配。如果两个都成立，答案为 $2$，否则无解。
+ 情况 III，判断 $[x+1,y]$ 是否合法，并且判断右括号 $x$ 是否匹配。如果两个都成立，答案为 $2$，否则无解。
+ 情况 IV，判断 $[x+1,y-1]$ 是否合法，并且判断右括号 $x$ 是否匹配、左括号 $y$ 是否匹配。如果三个都成立，答案为 $3$，否则无解。

注意空区间的处理。

到此为止，我们已经解决了没有修改的情况。

### 问题 4：如何修改

首先考虑单点修改。把 $x$ 取反，相当于把 $a_x+2$ 或 $-2$。体现在前缀和数组上，就是对 $[x, n]$ 做区间加。

然后是区间修改 $[l,r]$，考虑左/右括号对前缀和的贡献，不难发现需要分段考虑：

+ 对 $i\in[r+1,n]$，$s_i'\gets s_i+2(cnt_{-1}[l,r]-cnt_1[l,r])=s_i-2(s_r-s_{l-1})$，其中 $cnt_1[l,r],cnt_{-1}[l,r]$ 为 $[l,r]$ 中 $1/-1$ 的个数。
+ 对 $i\in [l,r]$，$s_i'\gets s_i+2(cnt_{-1}[l, i]-cnt_1[l, i])=-s_i+2\times s_{l-1}$。

第一个操作是区间加，第二个是区间先乘后加，因为要乘负数，所以除了最小值还得维护最大值，于是题目变成了【模板】线段树 2，整个题就做完了。

代码实现细节很多，非常容易写错，具体见代码：

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N=2e5+10, INF=0x3f3f3f3f3f3f3f3f;
struct Node{int mn, mx, mul, add;};
string t;
int n, m, ans;

void fastio(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
}
struct SGT{// 线段树
	Node tr[N<<2]; int a[N];
	void pushup(int u){
		tr[u].mx=max(tr[u<<1].mx, tr[u<<1|1].mx);
		tr[u].mn=min(tr[u<<1].mn, tr[u<<1|1].mn);
	}
	void build(int u, int l, int r){
		tr[u]={0, 0, 1, 0};// 注意给mul赋初值1
		if(l==r){
			tr[u]={a[l], a[l], 1, 0};
			return;
		}
		int mid=(l+r)>>1;
		build(u<<1, l, mid); build(u<<1|1, mid+1, r);
		pushup(u);
	}
	void markm(Node &t, int mul){// 打乘法标记
		if(mul==1) return;
		t.mul*=mul;
		t.add*=mul;
		int mx=t.mx, mn=t.mn;
		if(mul>0){// 按mul的正负分类
			t.mn=mn*mul;
			t.mx=mx*mul;
		}
		else{
			t.mn=mx*mul;// 乘负数时max,min要互换
			t.mx=mn*mul;
		}
	}
	void marka(Node &t, int add){// 打加法标记
		if(add==0) return;
		t.add+=add;
		t.mx+=add;
		t.mn+=add;
	}
	void pushdown(int u){
		markm(tr[u<<1], tr[u].mul);// 先乘后加
		marka(tr[u<<1], tr[u].add);
		markm(tr[u<<1|1], tr[u].mul);
		marka(tr[u<<1|1], tr[u].add);
		tr[u].mul=1; tr[u].add=0;
	}
	void change(int u, int l, int r, int ql, int qr, int mul, int add){//修改：对区间[ql, qr]先乘上mul，再加上add 
		if(ql>qr) return;// 特判空区间 
		if(ql<=l && r<=qr){
			markm(tr[u], mul);
			marka(tr[u], add);
			return;
		}
		pushdown(u);
		int mid=(l+r)>>1;
		if(ql<=mid) change(u<<1, l, mid, ql, qr, mul, add);
		if(qr>mid) change(u<<1|1, mid+1, r, ql, qr, mul, add);
		pushup(u);
	}
	int qmin(int u, int l, int r, int ql, int qr){
		if(ql>qr) return INF;// 特判空区间，并返回INF（不能返回0，否则后面判空区间时会错）
		if(ql<=l && r<=qr) return tr[u].mn;
		pushdown(u);
		int mid=(l+r)>>1;
		if(ql<=mid && qr>mid)
			return min(qmin(u<<1, l, mid, ql, qr), qmin(u<<1|1, mid+1, r, ql, qr));
		if(ql<=mid) return qmin(u<<1, l, mid, ql, qr);
		return qmin(u<<1|1, mid+1, r, ql, qr);
	}
}T;
inline bool pd(int l, int r){// 判断子串[l,r]是否为合法括号序列
	int x=T.qmin(1, 0, n, l, r), y=T.qmin(1, 0, n, l-1, l-1), z=T.qmin(1, 0, n, r, r);
	return x>=y && z==y;
}
inline bool pdl(int x){// 判断左括号位置x是否匹配
	return T.qmin(1, 0, n, x+1, n)<=T.qmin(1, 0, n, x-1, x-1);// 注意-1
}
inline bool pdr(int x){// 判断右括号位置x是否匹配
	return T.qmin(1, 0, n, 0, x-1)<=T.qmin(1, 0, n, x, x);
}
signed main(){
	fastio();
	cin>>n>>m;
	cin>>t; t=" "+t;
	for(int i=1; i<=n; i++){
		T.a[i]=T.a[i-1];
		if(t[i]=='(') T.a[i]++;
		else T.a[i]--;
	}
	T.build(1, 0, n);// 前缀和数组的0下标也是有用的
	// 线段树要记得建树 
	while(m--){
		int ch, l, r; cin>>ch>>l>>r;
		if(ch==1){
			int x=T.qmin(1, 0, n, l-1, l-1), y=T.qmin(1, 0, n, r, r);
			T.change(1, 0, n, r+1, n, 1, 2*(x-y));
			T.change(1, 0, n, l, r, -1, 2*x);
		}
		else{
			if(l==r){cout<<"0\n"; continue;} 
			if(l>r) swap(l, r);// 特判 
			int x=T.qmin(1, 0, n, l, l)-T.qmin(1, 0, n, l-1, l-1);// 查询x是哪种括号 
			int y=T.qmin(1, 0, n, r, r)-T.qmin(1, 0, n, r-1, r-1);
			if(x==1 && y==-1){// I
				if(pd(l, r)) cout<<"1\n";// x,y和l,r不要打混
				else cout<<"-1\n";
			}
			else if(x==1 && y==1){// II
				if(pd(l, r-1) && pdl(r)) cout<<"2\n";
				else cout<<"-1\n";
			}
			else if(x==-1 && y==-1){// III
				if(pd(l+1, r) && pdr(l)) cout<<"2\n";
				else cout<<"-1\n";
			}
			else if(x==-1 && y==1){// IV
				if(pd(l+1, r-1) && pdr(l) && pdl(r)) cout<<"3\n";
				else cout<<"-1\n";
			}
			else cout<<"-1\n"; 
		}
	}
	return 0;
}
```
