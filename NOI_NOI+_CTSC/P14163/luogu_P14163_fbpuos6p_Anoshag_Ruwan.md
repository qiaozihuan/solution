应该在场上中前期做出的计数题。

首先，对于没有 $\text{NaN}$ 的常规情况，堆排列，顾名思义也顾题面思义，就是满足小根堆性质即 $\forall i\in [1,\frac{n}{2}),P_i<\min(P_{2i},P_{2i+1})$ 的排列，每个堆排列对应 $n$ 个节点的完全二叉树一种可能的遍历序。回顾树的遍历序计数公式，令 $Size(x)$ 表示以 $x$ 为根的子树大小，则 $Dcnt(n)=\frac{n!}{\prod_xSize(x)}$。

对于非常规元素 $\text{NaN}$，不难发现它的意义就是完全隔断所有经过它的路径，将整棵树分为它的子树以外、它的左子树和右子树 $3$ 个完全独立（可以为空）的部分，设它的左子树、右子树为 $l_x,r_x$，答案为

$\frac{1}{n!}\sum\limits_{x}\frac{(n-1)!}{(n-Size_x)!(Size_{l_x})!(Size_{r_x})!}Dcnt(子树的补树)Dcnt(L_x)Dcnt(R_x)$。

化简一下发现阶乘项都可以消去，而对于除去 $\text{NaN}$ 所在位置及其祖先的节点外，对答案的贡献也与 $Dcnt(n)$ 一致，记 $S_x$ 为 $x$ 的祖先集合（不包括自身），于是答案可以写作

$\frac{Dcnt(n)}{n}\sum\limits_{x}Size(x)\prod\limits_{y\in S_x}\frac{Size(y)}{Size(y)-Size(x)}$。

此时真正进入实现的主体部分：如何对 $n$ 个节点的完全二叉树统计每个节点的贡献之和？

![以 n=25 为例](https://cdn.luogu.com.cn/upload/image_hosting/bmf7gwkg.webp)

考虑一棵完全二叉树具有如下性质：将其以从根节点到 $n$ 的路径分开，有且仅有这条路径上的点（图中红点）对应的子树可能不为满二叉树。进一步地，以 $n$ 节点本身距离为 $1$ 算起，对这条路径上到 $n$ 节点距离为 $k$ 的这层，其左侧所有点（图中蓝点）对应的满二叉树深度均为 $k$，右侧所有点（图中黄点）对应的满二叉树均为深度为 $k-1$。

于是可以逐层处理，先预处理出 $f_{k,q}$ 表示深度为 $k$ 的满二叉树对深度为 $q$ 的满二叉树产生的贡献。对于每一层，先单独处理这一层对应在路径上的红点，随后模拟从 $1$ 号节点沿路径跳到该节点的过程：使用前缀积记录已走过的点对这两种满二叉树的贡献，每当略过了一棵满二叉树，将整棵子树依照其在左/右侧统计其所有目标层节点的贡献。

细节问题：当函数内的多个参数中出现改变变量值或调用其他函数的表达式时，注意对这些参数的处理顺序是从右到左的。

时间复杂度为 $O(T\log P\log ^2N)$，其中 $\log P$ 来自逆元。
```cpp
#include<cstdio>
#include<algorithm>
#define LL long long
const int p=1e9+7;
LL a[71],b[71],c[71],f[71][71],c1,c2,c3;
inline LL ksm(LL x,LL y){
	LL k=1,l=x;
	while(y){if(y&1)k=k*l%p;l=l*l%p,y>>=1;}
	return k;}
inline LL add(LL x,LL y){return x+y>=p?x+y-p:x+y;}
inline LL rd(){
	LL i=0;char g=getchar();
	while(g>57||g<48)g=getchar();
	while(g>47&&g<58)i=(i<<3)+(i<<1)+g-48,g=getchar();
	return i;
}
inline LL dcnt(LL n,LL q){
	if(n+1==b[q])return a[q];
	if(b[q-1]+b[q-2]>n)return dcnt(n-b[q-2],q-1)*a[q-2]%p*n%p;
	return dcnt(n-b[q-1],q-1)*a[q-1]%p*n%p;
}
inline LL fcnt(LL n,LL q,LL k){
	if(!q)return 0;
	c1=c1*c[q+k]%p,c2=c2*(c[q+k]-b[k]+1)%p,c3=c3*(c[q+k]-b[k-1]+1)%p;
	if(n>=b[q]+b[q-1])return add(fcnt(n-b[q],q-1,k),c1*ksm(c2,p-2)%p*f[k][k+q-1]%p*b[q-1]%p);
	return add(fcnt(n-b[q-1],q-1,k),c1*ksm(c3,p-2)%p*f[k-1][k+q-2]%p*b[q-1]%p);
}
int main()
{
	LL i,j,k,l,m,n,t=rd(),u;
	for(i=b[0]=a[0]=1;b[i-1]<p;i++)
		b[i]=b[i-1]<<1,a[i]=a[i-1]*a[i-1]%p*(b[i]-1)%p;
	for(k=i-1,i=1;i<k;i++)for(j=i+1,f[i][i]=b[i]-1;j<=k;j++)
		f[i][j]=f[i][j-1]*(b[j]-1)%p*ksm(b[j]-b[i],p-2)%p;
	while(t--){
		n=rd(),l=0;for(k=0;b[k]<=n;k++);m=ksm(n*dcnt(n,k)%p,p-2);
		for(i=n,j=c[1]=1;i;i>>=1,j++)c[j+1]=c[j]+((i&1)?b[j]:b[j-1]);
		for(i=1;i<=k;i++){
			for(j=i+1,u=c[i];j<=k;j++)u=u*c[j]%p*ksm(c[j]-c[i],p-2)%p;
			c1=c2=c3=1,l=add(l,fcnt(n,k-i,i));
			l=add(l,u),n>>=1;}
		printf("%lld\n",l*m%p);
	}return 0;
} 
```
