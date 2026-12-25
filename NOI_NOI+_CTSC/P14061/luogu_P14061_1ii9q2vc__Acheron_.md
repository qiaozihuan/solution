验题人题解。

同时做个小调查：

如果你觉得这题太卡常，扣 1。

如果你觉得这题数据太水，扣 2。

## 思路

首先不难贪心，每次只选出长度为 $k$ 或 $k+1$ 的回文串。然后发现可以贪心地选串，每次从左往右扫，发现后 $k$ 或 $k+1$ 个字符构成了回文串，就贪心地选上，就可以做到 $n^2$ 了。

发现答案不超 $\dfrac{n}{k}$，启发使用根号分治。

对于小于等于 $\sqrt n$ 的部分，考虑特殊性质，即 $k$ 相同的做法，然后做根号遍。

维护一个指针 $pos$，初始等于 $l$，每次找到 $pos$ 后第一个长度为 $k$ 或 $k+1$ 的回文串，把 $pos$ 改为回文串结尾下标 $+1$，当 $pos>r$ 时停止。每次相当于询问上述操作能够进行几次。可以考虑倍增维护跳的过程，那这个部分的复杂度可以做到 $O(n\sqrt n\log n)$，瓶颈在于预处理。

发现预处理复杂度是 $O(n\sqrt n\log n)$ 的，而查询复杂度是 $O(q\log n)$ 的，并不平衡，考虑平衡掉这个 $\log$。

可以以使用分块，维护每个下标第一次跳出块的位置和跳跃次数，称其为大跳，普通跳为小跳。每次查询，能大跳就大跳，否则小跳，那么每个查询跳跃次数为 $O(\dfrac{n}{B}+B)$，而预处理是 $O(n)$ 的。

再考虑大于 $\sqrt n$ 的部分，可以延续 $O(n^2)$ 的做法，每次找到下一个回文串的位置。考虑如何快速找到下一个回文串。

考虑使用 manacher 找出每个位置的回文半径，相当于要找到某个位置后第一个回文半径大于某个数的位置，可以使用二分加哈希表的方式做到 $O(q\sqrt n\log n)$。

同样发现这样预处理复杂度是 $O(n\log n)$，询问复杂度是 $O(q\sqrt n\log n)$，同样考虑平衡复杂度。

同样可以考虑分块，但这样比较复杂（而且可能比较慢），这里暂且不表。

考虑按照 $k$ 从小到大扫描线，这样问题就变成每次在序列内删一个数，每次查找某个位置的后继，可以使用序列并查集做到 $O(n\alpha)$。

把 $\alpha$ 看成常数，总复杂度就是 $O(n+q)\sqrt n$。

当然用分块就是严格根号了。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5;
int n,m,siz,tot,d1[N],d2[N],bel[N],nxt1[N],nxt2[N],num[N],ans[N],f1[N],f2[N];
char a[N];
bool vis[N];
vector<int> g1[N],g2[N],q[N];
struct node{
	int id,l,r,k;
}d[N];
bool cmp(node x,node y){
	return x.k<y.k;
}
void manacher(){
	for(int i=1,l=1,r=0;i<=n;i++){
		int k=i>r?1:min(d1[l+r-i],r-i+1);
		while(1<=i-k&&i+k<=n&&a[i-k]==a[i+k]) k++;
		d1[i]=k;
		if(i+k-1>r){
			l=i-k+1;
			r=i+k-1;
		}
	}
	for(int i=1,l=1,r=0;i<=n;i++){
		int k=i>r?0:min(d2[l+r-i+1],r-i+1);
		while(1<=i-k-1&&i+k<=n&&a[i-k-1]==a[i+k]) k++;
		d2[i]=k;
		if(i+k-1>r){
			l=i-k;
			r=i+k-1;
		}
	}
}
bool check(int l,int r){
	if((r-l+1)%2) return d1[(l+r)/2]>(r-l)/2;
	else return d2[(l+r+1)/2]>(r-l)/2;
}
int calc(int l,int r){
	int x=l,s=0;
	while(nxt2[x]<=r) s+=num[x],x=nxt2[x];
	while(nxt1[x]<=r) s++,x=nxt1[x];
	return s;
}
int find(int *f,int x){
	if(x==f[x]) return x;
	return f[x]=find(f,f[x]);
}
int slv1(int x,int k){
	if(x+k-1>n) return n+2;
	else return find(f1,x+(k-1)/2)+(k+1)/2;
}
int slv2(int x,int k){
	if(x+k-1>n) return n+2;
	else return find(f2,x+k/2)+k/2;
}
int slv(int x,int k){
	if(k&1) return min(slv1(x,k),slv2(x,k+1));
	else return min(slv2(x,k),slv1(x,k+1));
}
int main(){
	scanf("%d%d%s",&n,&m,a+1);
	for(int i=1;i<=m;i++){
		scanf("%d%d%d",&d[i].l,&d[i].r,&d[i].k);
		d[i].r++;
		d[i].id=i;
	}
	manacher();
	siz=550;
	sort(d+1,d+m+1,cmp);
	for(int i=1;i<=m;i++) if(d[i].k>siz) q[d[i].k].push_back(i),tot++;
	for(int i=1;i<=n;i++) bel[i]=(i+siz-1)/siz;
	bel[n+1]=bel[n+2]=bel[n]+1;
	nxt1[n+1]=nxt2[n+1]=n+2;
	for(int k=1,i=1;k<=siz;k++){
		for(int i=n;i>=1;i--){
			if(i+k-1<=n&&check(i,i+k-1)) nxt1[i]=i+k;
			else if(i+k<=n&&check(i,i+k)) nxt1[i]=i+k+1;
			else nxt1[i]=nxt1[i+1];
			if(bel[nxt1[i]]>bel[i]) nxt2[i]=nxt1[i],num[i]=1;
			else nxt2[i]=nxt2[nxt1[i]],num[i]=num[nxt1[i]]+1;
		}
		while(i<=m&&d[i].k==k){
			ans[d[i].id]=calc(d[i].l,d[i].r);
			i++;
		}
	}
	for(int i=1;i<=n;i++){
		g1[d1[i]].push_back(i);
		g2[d2[i]].push_back(i);
	}
	for(int i=1;i<=n+1;i++) f1[i]=f2[i]=i;
	for(int k=1;k<=n;k++){
		for(auto i:g1[k/2]) if(i==f1[i]) f1[i]=i+1;
		for(auto i:g2[(k-1)/2]) if(i==f2[i]) f2[i]=i+1;
		for(auto i:q[k]){
			while(d[i].l<=d[i].r){
				d[i].l=slv(d[i].l,k);
				if(d[i].l<=d[i].r) ans[d[i].id]++;
			}
		}
	}
	for(int i=1;i<=m;i++) printf("%d\n",ans[i]);
	return 0;
}
```
