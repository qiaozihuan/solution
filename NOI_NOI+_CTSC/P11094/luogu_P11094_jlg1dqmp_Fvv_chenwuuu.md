## 前言

我觉得其他题解讲得还可以，但是有些地方还是不够详细~再加上我的码风应该算是比较容易看懂的~，所以就想发篇题解。

## 分析

这里直接把题目描述略过了，默认读者应该没有读错题或没读题的情况。

首先一棵树肯定要么向左倒要么向右倒，这里用向左倒举例，这棵树能倒下就意味着它能砸到的 $x_i - h_i $ 到 $x_i - 1$ 范围内的其他树都已经被砍了。那么这一段的树该怎么砍嘞？如果可以直接向右砍的话肯定会需要更小的区间，不能的话就只能继续向左，而我们要的是区间最大砍树量，所以这一段的树肯定是能向右就向右。

那么我们可以想到处理出一个数组来存一棵树向左至少砍掉下标是几的树才能向左砍，记为 $L_i$，向右同理。

接下来想办法搞定这个数组。

我们令 $j = i - 1$ 如果 $x_j + h_j \le x_i$ 那 $L_i$ 就可以直接取 $j$ 了，否则要把 $j$ 左边需要砍的树砍掉，让 $j = L_j$，此时 $j$ 到 $i - 1$ 的树都砍掉了，继续向左判断左边下一棵树会不会被 $i$ 砸到，会砸到就继续上面的操作。

搞定了 $L$ 和 $R$ 这两个数组后剩下的就是计数了。

先想暴力方法：对于每一次询问，查询区间内有多少个 $i$ 满足 $L_i \ge l \lor R_i \le r$，时间复杂度 $O(n^2)$。

发现只看 $L_i \ge l$ 或只看 $R_i \le r$ 都可以离线下来用扫描线处理，那两个都看是不是也可以呢？是可以的，把多余的减掉就好了（废话），因为同时满足两个条件的被加了两次，所以多余的部分就是同时满足两个条件的部分。

只看 $L_i \ge l$ 的话可以从右向左扫一遍，每次在树状数组的 $L_i$ 位置加一，只看 $R_i \le r$ 只需要倒一下就好了。而删掉多余的部分就没有这么简单了（虽然也不难），我们可以给所有的树按 $R_i$ 排个序（按 $L_i$ 排也可以，后面倒一下），然后从左到右遍历一遍，每次只有遇到 $R_i$ 等于现在遍历到的位置才让树状数组中 $L_i$ 位置的答案加一。复杂度的话大概是 $O((n+q) \log n)$。

## 代码

代码实现如下。

```cpp
#include<bits/stdc++.h>
#define ll long long
const int N = 2e6 + 10;
const int mod = 1e9 + 7;
using namespace std;
inline int read() {
	char c = getchar();
	int x = 0, w = 1;
	while (c < '0' or c > '9') {
		if (c == '-')w = -1; 
		c = getchar();
	}
	while (c >= '0' and c <= '9') {
		x = x * 10 + c - '0';
		c = getchar();
	}
	return x * w;
}
inline void write(int x) {
	if (x < 0)putchar('-'), x = -x;
	char c[101] = {};
	int cnt = 0;
	do {
		c[++cnt] = x % 10 + '0';
		x /= 10;
	} while (x);
	while (cnt) putchar(c[cnt--]);
	putchar('\n');
}

int n,m;
int x[N],h[N];
struct node{
	int L,R;
}t[N];
struct question{
	int l, r, id;
}q[N];

int tree[N];
void add(int x,int v){
	if(!x)return;
	for(;x<=n;x+=x&-x)tree[x]+=v;
}
int query(int x){
	int res=0;
	for(;x;x-=x&-x)res+=tree[x];
	return res;
}

int ans[N];

int main() {
	n=read();m=read();
	for(int i=1;i<=n;i++)x[i]=read(),h[i]=read();
	for(int i=1;i<=m;i++)q[i]={read(),read(),i};
	
	t[1].L=0;
	for(int i=2,j;i<=n;i++){
		if(x[i]-h[i]<x[1]){t[i].L=0;continue;}
		j=i-1;
		while(j>0 and x[i]-h[i]<x[j]){
			if(x[j]+h[j]>x[i])j=t[j].L;
			j--;
		}
		t[i].L=j+1;
	}
	t[n].R=n+1;
	for(int i=n-1,j;i;i--){
		if(x[i]+h[i]>x[n]){t[i].R=n+1;continue;}
		j=i+1;
		while(j<=n and x[i]+h[i]>x[j]){
			if(x[j]-h[j]<x[i])j=t[j].R;
			j++;
		}
		t[i].R=j-1;
	}
	
	//只看R[i]<=r
	sort(q+1,q+m+1,[&](question x,question y){return x.l>y.l;});
	for(int l=n,j=1;l;l--){
		add(t[l].R,1);
		while(j<=m and q[j].l==l)ans[q[j].id]+=query(q[j].r),j++;
	}

	//只看L[i]>=l
	memset(tree,0,sizeof tree);
	sort(q+1,q+m+1,[&](question x,question y){return x.r<y.r;});
	for(int r=1,j=1;r<=n;r++){
		add(t[r].L,1);
		while(j<=m and q[j].r==r)ans[q[j].id]+=query(r)-query(q[j].l-1),j++;
	}
	
	//减去同时满足两个条件的多余部分
	memset(tree,0,sizeof tree);
	sort(t+1,t+n+1,[&](node x,node y){return x.R<y.R;});
	for(int r=1,j=1,k=1;r<=n;r++){
		while(j<=n and t[j].R==r)add(t[j].L,1),j++;
		while(k<=m and q[k].r==r)ans[q[k].id]-=query(r)-query(q[k].l-1),k++;
	}
	/*按L[i]排序 
	sort(q+1,q+m+1,[&](question x,question y){return x.l>y.l;});
	因为遍历顺序变了，所以询问也要排个序，或者直接把上面两块只看单个条件的部分掉一下顺序也可以
	sort(t+1,t+n+1,[&](node x,node y){return x.L>y.L;});
	for(int l=n,j=1,k=1;l;l--){
		while(j<=n and t[j].L==l)add(t[j].R,1),j++;
		while(k<=m and q[k].l==l)ans[q[k].id]-=query(q[k].r),k++;
	}
	*/
	for(int i=1;i<=m;i++)write(ans[i]);
	return 0;
}
```

## 温馨提示

千万不要抄题解哦。
