题意简述：

给你一个长度为 $n$ 的序列，给出 $q$ 个询问 $[m,l,r]$ 表示序列进行 $m$ 次冒泡排序后（从小到大）位于第 $l$ 到 $r$ 的位置的数字之和。

思路：

每一轮冒泡排序都最多只会将每一个数向右移一个位置，$m$ 轮排序就最多向右移 $m$ 个位置。而 $m$ 轮冒泡排序后，前 $m$ 大的数会在最后的 $m$ 个位置。所以可以总结出一个结论。区间 $[1,n]$ 中的数进行 $m$ 次冒泡排序后，$[n-m+1,n]$ 中的数字之和为 $[1,n]$ 中前 $m$ 大的数字之和，$[1,n-m]$ 中的数字之和为整个区间之和减去前 $m$ 大的数字之和。

那么由上面的结论中分析，又可以得出一个结论，进行 $m$ 次冒泡排序后 $[1,x]$ 中的数字之和为 $[1,\min(n,x+m)]$ 中前 $x$ 小的数字之和。

对于这一个结论可能需要证明，具体如下：令 $[1,x]$ 中为 $[1,\min(n,x+m)]$ 前 $m$ 大的数的数量为 $y$。如果从 $[1,x]$ 中取出这 $y$ 个数放到后面，那么定然会从后面会移进来 $y$ 个数，且移进来的这 $y$ 个数一定会小于取出来的 $y$ 个数，此时，$[1,x]$ 中的数就是 $[1,\min(n,x+m)]$ 中的前 $x$ 小的数字。特殊的，如果 $n \le x+m$，有些原来在 $[1,n]$ 中且是前 $m$ 大的数可能仍在 $[1,n]$ 中，但是显然的越小越前面，所以结论仍然成立。

利用这个结论，我们可以求出 $[1,1+l-1]$ 中的数字之和以及 $[1,1+r-1]$ 中的数字之和，相减即为答案。用主席树维护即可。

代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define IOS ios::sync_with_stdio(false);cin.tie(0);cout.tie(0)
#define endl '\n'
const int N=5e5+5;
int n,m,a[N],b[N],len;
int val[N<<5],num[N<<5];
int ls[N<<5],rs[N<<5];
int rt[N],cnt;
void build(int &x,int l,int r){
	x=++cnt;
	if(l==r)return;
	int mid=l+r>>1;
	build(ls[x],l,mid);
	build(rs[x],mid+1,r);
	return;
}
void add(int &x,int lx,int l,int r,int pos){
	x=++cnt;
	val[x]=val[lx]+b[pos];
	num[x]=num[lx]+1;
	ls[x]=ls[lx];
	rs[x]=rs[lx];
	if(l==r)return;
	int mid=l+r>>1;
	if(pos<=mid)add(ls[x],ls[lx],l,mid,pos);
	else add(rs[x],rs[lx],mid+1,r,pos);
	return;
}
int query(int x,int l,int r,int k){
	if(l==r)return num[x]<=k?val[x]:k*b[l];
	if(!k)return 0;
	if(num[x]<=k)return val[x];
	int mid=l+r>>1;
	if(num[ls[x]]>=k)return query(ls[x],l,mid,k);
	else return val[ls[x]]+query(rs[x],mid+1,r,k-num[ls[x]]);
}
signed main(){
	IOS;
	cin>>n;
	for(int i=1;i<=n;++i)cin>>a[i],b[i]=a[i];
	sort(b+1,b+n+1);
	len=unique(b+1,b+n+1)-b-1;
	for(int i=1;i<=n;++i)a[i]=lower_bound(b+1,b+len+1,a[i])-b;
	build(rt[0],1,len);
	for(int i=1;i<=n;++i)add(rt[i],rt[i-1],1,len,a[i]);
	cin>>m;
	int _=0;
	for(int i=1;i<=m;++i){
		int opt;cin>>opt;
		if(opt==2){
			int l,r;
			cin>>l>>r;
			if(l>r)swap(l,r);
			cout<<query(rt[min(r+_,n)],1,len,r)-query(rt[min(l-1+_,n)],1,len,l-1)<<endl;
		}
		else ++_;
	}
	return 0;
}
```
[记录](https://www.luogu.com.cn/record/243418672)。
