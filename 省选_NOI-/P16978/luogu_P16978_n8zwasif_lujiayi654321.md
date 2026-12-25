## Solution
涉及质因子直接线性筛 $\mathcal O(V)$ 求出 $10^7$ 范围内质数。

一个点能成为某个子树的祖先，当且仅当它与子树内任意一点互质。而中序遍历下一棵子树一定是连续的一段，因此可以预处理出每个点的极大互质区间 $[L_i,R_i]$。  
具体的，记录每个质因子的前驱、后缀，然后分解出当前数的质因子，记录左右端点并更新该因子前驱、后缀。

考虑一个根什么时候合法，发现对于当前区间 $[l,r]$ 必须满足 $[l,r]\subset[L_i,R_i]$ 时，区间内任意一点与根互质。

对于每个区间，可以 $\mathcal O(L)$ 扫一遍，check 每个点找出一个合法根，其中 $L$ 是区间长度。最坏情况下，树退化成链，时间复杂度是 $\mathcal O(n^2)$ 的，无法通过。

当树的形态近似于链时，每一层的根一定都是极度偏离中心的。考虑启发式合并的思路，我们可以设置两个指针，分别从区间两端向中间 check，设点 $k$ 为找到的根，最多找 $2\times\min\{k-L,R-k\}$ 次即可。  
类比于启发式合并，易知这种做法大约是 $\mathcal O(n\log n)$ 的。
:::info[Q&A]{open}
Q1：假如区间内存在多个合法根，任取其中一个会对子区间造成不同影响吗？  
A1：不会。考虑两个合法根 $k_1,k_2$（$k_1<k_2$）的情况。如果选择 $k_1$ 并划分成两个子区间，易知 $k_2$ 在子区间内一定也是合法根。于是取 $k_2$ 为子树的根，发现原区间被分成了三个区间：初级子区间（根 $k_1$）$[l,k_1)$，次级子区间（根 $k_2$）$(k_1,k_2)$ 和 $(k_2,r]$。同理，先按 $k_2$ 划分也可以得到这三个区间。状态只和这三个子区间内部有关，和划分方式无关。

---
Q2：当树的形态接近完全二叉树时，这种查找方式会不会退化到 $\mathcal O(n^2)$？  
A2：当合法根位于中点附近时，单次查找的确会退化到 $O(L)$，但是此时树的层数就会大大减少，逼近 $\log n$，因此总复杂度还是 $\mathcal O(n\log n)$ 左右。
:::

综上所述，时间复杂度为 $\mathcal O(V+n\pi(\sqrt V)+n\log n)$，其中 $\pi(x)$ 表示不超过 $x$ 的质数个数。
## Code
实现时注意使用线性筛。  
~~我不会告诉你我已经忘了线性筛怎么写了。~~
:::success[[AC](https://www.luogu.com.cn/record/296359849) Code]
```cpp
#include <cstdio>
#include <cstdlib>
#include <cstring>
#define re register
inline void read(int &x) {
	re char c; while((c=getchar())<'0');
	do x=(x<<1)+(x<<3)+(c^48);
	while((c=getchar())>'-');
}
void write(int x) {
	if(x>9) write(x/10);
	putchar(x%10|48);
}
const int N=1e6+6,V=1e7+1;
bool isPrime[V];
int a[N],p[664580],tot,Lbound[V],Rbound[V],L[N],R[N],fa[N];
// 线性筛预处理质因子方便处理
inline void init() {
	for(re int i=2;i!=V;++i) {
		if(!isPrime[i]) p[++tot]=i;
		for(re int j=1;j<=tot && i*p[j]<V;++j) {
			isPrime[i*p[j]]=true;
			if(i%p[j]==0) break;
		}
	}
}
inline void Max(int &a,int b) {if(a<b) a=b;}
inline void Min(int &a,int b) {if(a>b) a=b;}
#define check(i) L[i]<=l && R[i]>=r
int solve(int l,int r) {
	if(l==r) return l;
	int pos=-1;
	// 双指针从两端向中间 check
	for(re int i=l,j=r;i<=r;++i,--j) {
		if(check(i)) {pos=i; break;}
		if(check(j)) {pos=j; break;}
	}
	if(~pos) {
		if(l!=pos) fa[solve(l,pos-1)]=pos;
		if(r!=pos) fa[solve(pos+1,r)]=pos;
		return pos;
	}
	// 区间无解即全局无解
	puts("impossible"),exit(0);
}
int main()
{
	init();
	int n; scanf("%d",&n);
	for(re int i=0;i!=n;) {
		read(a[++i]);
		int x=a[i]; L[i]=1;
		for(re int j=0;isPrime[x];) {
			if(x%p[++j]==0) {
				int P=p[j];
				Max(L[i],Lbound[P]+1),Lbound[P]=i;
				// 先用前驱更新 L[i]，再用 i 更新前驱
				// L[i] 取 a[i] 所有因子中最后出现的一个
				while((x/=P)%P==0);
			}
		}
		if(x!=1) Max(L[i],Lbound[x]+1),Lbound[x]=i;
	}
	for(re int i=1;i!=V;++i) Rbound[i]=n+1;
	for(re int i=n;i;--i) {
		int x=a[i]; R[i]=n;
		for(re int j=0;isPrime[x];)
			if(x%p[++j]==0) {
				int P=p[j];
				Min(R[i],Rbound[P]-1),Rbound[P]=i;
				// 后继同理
				while((x/=P)%P==0);
			}
		if(x!=1) Min(R[i],Rbound[x]-1),Rbound[x]=i;
	}
	solve(1,n);
	for(re int i=0;i!=n;write(fa[++i]),putchar(32));
	return 0;
}
```
:::
