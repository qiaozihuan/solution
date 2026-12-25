场上直接被代码能力送走了，下文中 $O(\log V)=O(k)$。

# $O(n \log^2 V)$

异或有三大方向考虑，线性基，01trie，还有一个忘了（可能是按位贪心？）

看到最小值最大，极其套路的，想到二分答案 $X$。原问题转化成求是否可以满足：

1. $\displaystyle \sum_{i\in S}b_i\le m$

2. $\forall i \in S [a_i + x \ge X]$

3. $\forall i \in U \backslash S [a_i \oplus x \ge X]$

然后就出现了，本题的关键性质：$a_i \oplus x \le a_i +x$。即为定向加强一定可以使得魔法值增大。

证明：$a_i \oplus x =a_i+x-2(a_i \operatorname{and} x)$。

所以说呢，如果我们想要所有数满足条件，那么如果选择的 $x$ 可以使得 $a_i \oplus x \ge X$ 那么就不需要定向加强了。

同理，如果我们有一个 $a_i +x < X$，那么这个 $a_i$ 就没救了，因为非定向加强更不行。判断完这个**必死条件**后，**所有的数经过定向加强后都可以满足 2、3 条件了**。

所以考场上一眼就知道可以建出 01trie，然后考察 $a_i \oplus x \geq X$，也就是可以不让这个数必需定向加强的方法。

类比 01trie [求最大两两异或和](https://www.luogu.com.cn/problem/P10471)的板子题，我们考虑从最高位开始逐步考虑。

用类似数位 dp 中 dfs 的方式，如果除去了去贴近 $X$ 的最低位限制 $\text{lim}$，则这棵子树范围内的 $x$ 就可以被任意达到 $a_i \oplus x \geq X$，否则继续递归，直到遇见第一个最高的比 $X$ 的当前的位值严格小的位值后，所到的子树内部的 $x$ 都符合条件。

其中，**子树内部的 $x$**，意味着**如果**在 trie 树上插入了这个 $x$，那么这个数会在这棵子树内被插入。

显然此时会分出 $\log V$ 个子树，在子树根部打上一个加标记后，我们就已经可以知道，如果我们要尝试 $x$，那么这个 $x$ 会帮哪些 $a_i$ 满足 $a_i \oplus x \geq X$ 这个条件。

能达到这一点以后，直接实现可以做到 $O(n \log^2 V)$ 了。


# $O(n \log V)$

根据经典的数据结构方法，我们就需要**利用数据结构性质平衡**了（比方说分块和二分结合就不好，线段树天生满足二分性质）。类比线段树上二分的方法，我们可以将二分放在求答案的途中，也就是 01trie 上二分了。或者说，按位贪心吧。

这是个好问题。我们考虑当我们正在 trie 上二分时，$X$ 后面的位还是 $0$，此时我们的另一个数位 dp 进程只需要考虑到前面的这些已经填好的位。因为如果 $X$ 的一位是 $0$ 的话就没有限制了。

所以我们贪心确定当前最高的没填的位时，直接递归左右子树即可，时间复杂度为遍历树的复杂度 $O(n \log V)$。

具体的说：

1. 如果这一位置想要选择 $1$？

+ $x$ 的这一位是 $0$ 吗？左子树里面就只能定向加强了。

+ $x$ 的这一位是 $1$ 吗？右子树里面就只能定向加强了。

2. 求之不得，使得这一位选 $0$ 吧。枚举 $x$ 选择 $0,1$，有一边就可以被普度苍生了（也就是失去最低位限制，剩下的位怎么填都可以不被定向加强）



代码：

```cpp
#include <bits/stdc++.h>
#define ii __int128
using namespace std;

int tr[15000007][2];
long long sz[15000007];
int b[100007];
ii mn[15000007],mx,a[100007];
int n,m,k,tot=1;
ii ans;
void read(ii &x){
    char c;bool f=0;
    while(((c=getchar())<'0'||c>'9')&&c!='-');
    if(c=='-') f=1,c=getchar();
    x=c-'0';
    while((c=getchar())>='0'&&c<='9') x=x*10+c-'0';
    if(f) x=-x;
}
void write(ii x){
    if(x<0) putchar('-'),x=-x;
    if(x>9) write(x/10);
    putchar(x%10+'0');
}
void clr(int x){
	tr[x][0]=tr[x][1]=0;
	mn[x]=mx;
	sz[x]=0;
	return;
}
void upd(ii x,int y){
	int p=1;
	for(int i=k-1;i>=0;i--){
		int z=(x>>i)&1;
		sz[p]+=y;
		mn[p]=min(mn[p],x);
		if(!tr[p][z]) tr[p][z]=++tot,clr(tot);
		p=tr[p][z];
	}
	sz[p]+=y;
	mn[p]=min(mn[p],x);
}
void dfs(int p,int d,int m,ii x,ii y,ii s){
	if(d==-1){
		ans=max(ans,s);
		return;
	}
	ii b=(ii)1<<d,mk=b-1;
	if(!p){
		ans=max(ans,y+(x|mk|b));
		return;
	}
	bool lx=sz[tr[p][0]]<=m&&(x|mk  )+min(y,mn[tr[p][0]])>=(s|b);
	bool ux=sz[tr[p][1]]<=m&&(x|mk|b)+min(y,mn[tr[p][1]])>=(s|b);
	if(lx) dfs(tr[p][1],d-1,m-sz[tr[p][0]],x  ,min(y,mn[tr[p][0]]),s|b);
	if(ux) dfs(tr[p][0],d-1,m-sz[tr[p][1]],x|b,min(y,mn[tr[p][1]]),s|b);
	if(!(lx||ux)){
		dfs(tr[p][0],d-1,m,x  ,y,s);
		dfs(tr[p][1],d-1,m,x|b,y,s);
	}
}
signed main(){
	int c,T;
	scanf("%d%d",&c,&T);
	while(T--){
		scanf("%d%d%d",&n,&m,&k);
		for(int i=1;i<=n;i++) read(a[i]);
		for(int i=1;i<=n;i++) scanf("%d",&b[i]);
		mx=(ii)1<<k;
		tot=1,clr(0),clr(1);
		for(int i=1;i<=n;i++) upd(a[i],b[i]);
		ans=0;
		if(sz[1]<=m) ans=mn[1]+mx-1;
		else dfs(1,k-1,m,0,mx,0);
		write(ans);
		printf("\n");
	}
	return 0;
}
```
