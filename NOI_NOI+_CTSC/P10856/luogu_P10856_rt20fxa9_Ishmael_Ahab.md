首先观察到这个下标的操作应该满足结合律，小证一下也确实如此。

> 设第一次操作数为 $x$，第二次为 $y$。
>
> 可以得到，$a'_i=a_{i\oplus x}$，$a''_i=a'_{i\oplus y}$
>
> 所以 $a''_i=a_{(i\oplus y)\oplus x}$，由于异或操作满足结合律和交换律，所以这个下标的操作满足结合律。

这启示我们将所有修改操作的数都异或起来得到一个 $x$，然后去求 $a'_i=a_{i\oplus x}$ 的颜色段数。

由于求的是颜色段数，就可以想到一个经典结论：颜色段数 $=r-l+1-\sum_{i=l}^{r-1}[a_i=a_{i+1}]$。

考虑使用线段树维护，当查询到当前区间 $[l,r]$ 时，将左右区间的答案减去 $[a[mid\oplus x]=a[(mid+1)\oplus x]]$ 即可。

现在考虑一个完整的区间的答案怎么求。

由于序列长度的特殊性，我们所有线段树区间的长度均是 $2^i$。

如果 $x\in[0,2^i)$，发现区间所有元素都是在内部交换；反之，由于高位 $1$ 的影响，本区间所有元素都会和另一个长度为 $2^i$ 区间交换，但是，$x \mod (2^i)$ 的部分依然还是内部的交换，这就启示我们对于一个长度为 $2^i$ 的区间实际上有用的 $x$ 只有 $[0,2^i)$，其他情况均可以通过与其他区间整体交换后计算 $x\mod (2^i)$ 的答案。

所以在线段树上对于每个结点维护 $x\in[0,r-l+1)$ 的答案，询问时，如果当前区间被完整包含在询问区间，就直接找出其在本层交换的区间，然后返回答案，否则从 $mid$ 分成两个区间，然后按上面处理左右区间方法即可。

```c++
#include<bits/stdc++.h>
using namespace std;
const int N=3e5+100; 
int a[N];
struct aaa{
	int l,r;
	vector<int> x;
	aaa operator +(const aaa &p)const {
		aaa ans;
		ans.l=l,ans.r=p.r;
		int mid=r,len=r-l+1;
		for(int i=0;i<=ans.r-ans.l;i++)
			ans.x.push_back(x[i%len]+p.x[i%len]-(a[mid^i]==a[(mid+1)^i]));
		return ans;
	}
}c[N<<2];

void build(int x,int l,int r){
	if(l==r){
		c[x].l=c[x].r=l;
		c[x].x.push_back(1);
		return;
	}
	int mid=(l+r)>>1;
	build(x<<1,l,mid),build(x<<1|1,mid+1,r);
	c[x]=c[x<<1]+c[x<<1|1];
}
int qu(int x,int l,int r,int now,int dep){
	if(l<=c[x].l&&c[x].r<=r){
		int len=c[x].r-c[x].l+1;
		int G=(c[x].l^now)/len+dep;
		return c[G].x[now%len];
	}
	int mid=(c[x].l+c[x].r)>>1;
	if(r<=mid)return qu(x<<1,l,r,now,dep<<1);
	else if(l>mid)return qu(x<<1|1,l,r,now,dep<<1);
	else return qu(x<<1,l,r,now,dep<<1)+qu(x<<1|1,l,r,now,dep<<1)-(a[mid^now]==a[(mid+1)^now]);
}
int main(){
	int T,k,m,n;
	scanf("%d%d%d",&T,&k,&m);
	n=(1<<k)-1;
	for(int i=0;i<=n;i++)
		scanf("%d",&a[i]);
	build(1,0,n);
	int lst=0,now=0;
	while(m--){
		int opt,x,y;
		scanf("%d%d",&opt,&x);
		if(opt==1){
			x=x^(T*lst); 
			now^=x;
		}
		else {
			scanf("%d",&y);
			x=x^(T*lst),y=y^(T*lst);  
			if(x>y)swap(x,y);
			printf("%d\n",lst=qu(1,x,y,now,1));
		}
	} 
}
```
