为什么 KMP 的题不能用哈希做？

字符串哈希，权值线段树。

核心思路：把题目描述中的数字串相等关系转化为两个字符串的相等关系，再用数据结构维护两个字符串的哈希值。

具体方法：

我们考虑将数字串以元素为第一关键字，以下标为第二关键字升序排序，设第一个字符串 $S$，$S_i$ 表示排序后第 $i$ 名对应的下标。把数字串中的元素计入桶，设第二个字符串 $P$ 表示桶数组中非零的数连起来组成的字符串。

可以用权值线段树（或平衡树）维护两个字符串的哈希值。以数组 $B$ 为例。遍历到下标为 $i$ 的元素时，在权值线段树 $B_i$ 位置上单点插入 $i$ 。定义 $siz1$ 为子树维护的 $S$ 子串长度， $siz2$ 为子树维护的 $P$ 子串长度。

对于线段树的最底层节点：维护 $S$，设原哈希值为 $h$，新哈希值为 $H$，则 $H=base\times h+i$，$siz1$ 自增。维护 $P$，若原来未计算该点的哈希值则改为计算该点的哈希值为 $1$，否则哈希值自增，$siz2$ 自增。

其他节点 $x$ 的合并标记：维护 $S$，$hashS_x=hashS_{ls}\times {base^{siz1_{rs}}}+hashS_{rs}$，$siz1_x=siz1_{ls}+siz1_{rs}$，证明需要用到求子串哈希值公式。维护 $P$ 可以类比。

设这样的方法得到 $S=S_B$,$P=P_{B}$。

对于数组 $A$，我们需要使该数据结构支持删除操作，这样就可以利用类似滑动窗口的思想维护区间字符串哈希和比较。删除其实很简单。

对于线段树最底层节点：维护 $S$，仔细想想即可发现，最先插入的一定最先删除，所以我们要删除的元素就是字符串的第一个元素，于是设原哈希值为 $h$ ，新哈希值为 $H$，则 $H=h-i\times base^{siz1-1}$，证明需要用到求子串哈希值公式。$siz1$ 自减。维护 $P$，若原来计算该点的哈希值为 $1$ 则改为不计算该点的哈希值，否则哈希值自减，$siz2$ 自减。

最后的比较字符串相等环节：直接比较 $P$ 与 $P_{B}$。对于 $S$，稍加思考可以发现，为了保证字符串起始下标统一，设目前维护到 $A$ 的子串起始下标为 $i$，统一到起始下标为 $0$，则字符串 $S$ 元素需要整体减去 $i$，结论是哈希值减去 $i\times(1+base+base^2+\cdots+base^{k-1})$，证明可以考虑字符串哈希按定义展开。

下附代码：
```
#include<iostream> 
using namespace std;
int n,k,s,a[500000],b[500000],ans[500000],cnt;
int v1[40000],v2[40000],sl[40000],sr[40000];
unsigned pw[500001],h1[40000],h2[40000],b1,b2,br;
void create(int d,int l,int r){
	if(l!=r){
		create(d<<1,l,(l+r)>>1);
		create(d<<1|1,((l+r)>>1)+1,r);
	}sl[d]=l,sr[d]=r,v1[d]=0,v2[d]=0,h1[d]=0,h2[d]=0;
	return;
}void update1(int d,int x,int c){
	if(sl[d]!=sr[d]){
		if(x<=sr[d<<1])update1(d<<1,x,c);
		else update1(d<<1|1,x,c);
		h1[d]=pw[v1[d<<1|1]]*h1[d<<1]+h1[d<<1|1],v1[d]=v1[d<<1]+v1[d<<1|1];
		h2[d]=pw[v2[d<<1|1]]*h2[d<<1]+h2[d<<1|1],v2[d]=v2[d<<1]+v2[d<<1|1];
	}else h1[d]=h1[d]*131+c,v1[d]++,h2[d]++,v2[d]=1;
	return;
}void update2(int d,int x,int c){
	if(sl[d]!=sr[d]){
		if(x<=sr[d<<1])update2(d<<1,x,c);
		else update2(d<<1|1,x,c);
		h1[d]=pw[v1[d<<1|1]]*h1[d<<1]+h1[d<<1|1],v1[d]=v1[d<<1]+v1[d<<1|1];
		h2[d]=pw[v2[d<<1|1]]*h2[d<<1]+h2[d<<1|1],v2[d]=v2[d<<1]+v2[d<<1|1];
	}else h1[d]-=c*pw[v1[d]-1],v1[d]--,h2[d]--,v2[d]-=(!h2[d]);
	return;
}//线段树单点添加删除
int main(){
	scanf("%d%d%d",&n,&k,&s),create(1,0,s),pw[0]=1;
	for(int i=1;i<=k;i++)pw[i]=pw[i-1]*131;
	for(int i=0;i<n;i++)scanf("%d",&a[i]);
	for(int i=0;i<k;i++)scanf("%d",&b[i]),update1(1,b[i],i),br+=pw[i];
	b1=h1[1],b2=h2[1],create(1,0,s);
	for(int i=0;i<k-1;i++)update1(1,a[i],i);
	for(int i=k-1;i<n;i++){
		update1(1,a[i],i);
		if(h1[1]-(i-k+1)*br==b1&&h2[1]==b2)ans[cnt]=i-k+2,cnt++;
		update2(1,a[i-k+1],i-k+1);
	}//滑动窗口记录答案
  printf("%d\n",cnt);
	for(int i=0;i<cnt;i++)printf("%d\n",ans[i]);
	return 0;
}
```
