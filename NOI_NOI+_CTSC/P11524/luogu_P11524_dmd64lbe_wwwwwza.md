若只有一堆积木时，题中的操作就是将满足条件的积木均匀地延中间位置铺开。那如果有几堆积木互相影响时，简单构思并大胆猜测，它们的坐标可以刻画成一段连续的区间且空了一个位置。

不论如何进行操作，所有积木的位置之和是一定的。所以对于一堆或几堆混在一起的积木，都可以用一个三元组 $(l,r,p)$ 来刻画，表示这些积木的位置填满了区间 $[l,r]$ 且除去 $p$ 的所有位置。特别地，如果一堆积木能完全填满区间 $[l,r]$，就用三元组 $(l,r+1,r+1) 来刻画$。

然后就是计算出三元组的具体数值，设一堆积木有 $num$ 个，位置之和为 $sum$。先判断是否能填满整个区间，即满足如下式子。

$$
\left\{\begin{matrix}
r-l+1=num 
\\
\frac{(l+r)\times(r-l+1)}{2}=sum
\end{matrix}\right.
$$
解得
$$
\left\{\begin{matrix}
l=\frac{\frac{2\times sum}{num}-num+1}{2}
\\
r=l+num-1
\end{matrix}\right.
$$

判断 $l,r$ 是否为整数即可。

否则要解如下式子。

$$
\left\{\begin{matrix}
r-l+1=num+1
\\
\frac{(l+r)\times(r-l+1)}{2}=sum+p
\end{matrix}\right.
$$

这个式子不太好解，就设 $p=l+k(0\le k<num)$。

可解得
$$
\left\{\begin{matrix}
l=\frac{\frac{2\times(sum+k)}{num}-num-1}{2}
\\
r=l+num
\end{matrix}\right.
$$

因为 $0\le k<num$，所以可以将 $k$ 忽略不计，将 $l$ 左右浮动一下即可找到正确的解。

若两堆积木混到了一起，就重新计算一起的 $(l,r,p)$，用栈来维护。

询问的时候前缀和维护一下即可。

时间复杂度 $O(m+q)$。

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e6+5;
int n,x,c,q,tot=0,pre[N];
struct node{
	int l,r,p;
}st[N];
node calc(int num,int sum){
	if((2*sum)%num==0&&(2*sum/num-num+1)%2==0){
		int l=(2*sum/num-num+1)/2,r=l+num-1;
		return {l,r+1,r+1};
	}
	int k=(2*sum/num-num-1)/2;
	for(int l=k-1;l<=k+1;l++){
		int r=l+num,p=(l+r)*(r-l+1)/2-sum;
		if(l<=p&&p<=r)return {l,r,p};
	}
	return {0,0,0};
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin >>n;
	for(int i=1;i<=n;i++){
		cin >>x>>c;
		node cnt=calc(c,x*c);
		while(tot&&cnt.l<=st[tot].r){
			int num=(cnt.r-cnt.l)+(st[tot].r-st[tot].l);
			int sum=(cnt.r-cnt.l+1)*(cnt.l+cnt.r)/2-cnt.p+
			(st[tot].r-st[tot].l+1)*(st[tot].l+st[tot].r)/2-st[tot].p;
			cnt=calc(num,sum),tot--;
		}
		st[++tot]=cnt;
	}
	for(int i=1;i<=tot;i++)pre[i]=pre[i-1]+(st[i].r-st[i].l); 
	cin >>q;
	int id=1;
	while(q--){
		cin >>x;
		while(x>pre[id])id++;
		x-=pre[id-1];
		int ans=st[id].l+x-1+(st[id].l+x-1>=st[id].p);
		cout <<ans<<"\n";
	}
	return 0;
}
```
