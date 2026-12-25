显然题意并不是很简洁。

题意简述：

给你一个长度为 $n$ 的序列，给出 $q$ 个询问 $[s,e,m,l,r]$ 表示下标 $s$ 到 $e$ 的子序列进行 $m$ 次冒泡排序后（从小到大）位于第 $l$ 到 $r$ 的位置的数字之和。

思路：

每一轮冒泡排序都最多只会将每一个数向右移一个位置，$m$ 轮排序就最多向右移 $m$ 个位置。而 $m$ 轮冒泡排序后，前 $m$ 大的数会在最后的 $m$ 个位置。所以可以总结出一个结论。区间 $[s,e]$ 中的数进行 $m$ 次冒泡排序后，$[e-m+1,e]$ 中的数字之和为 $[s,e]$ 中前 $m$ 大的数字之和，$[s,e-m]$ 中的数字之和为整个区间之和减去前 $m$ 大的数字之和。

那么由上面的结论中分析，又可以得出一个结论，进行 $m$ 次冒泡排序后 $[s,x]$ 中的数字之和为 $[s,\min(e,x+m)]$ 中前 $x$ 小的数字之和。

对于这一个结论可能需要证明，具体如下：令 $[s,x]$ 中为 $[s,\min(e,x+m)]$ 前 $m$ 大的数的数量为 $y$。如果从 $[s,x]$ 中取出这 $y$ 个数放到后面，那么定然会从后面会移进来 $y$ 个数，且移进来的这 $y$ 个数一定会小于取出来的 $y$ 个数，此时，$[s,x]$ 中的数就是 $[s,\min(e,x+m)]$ 中的前 $x$ 小的数字。特殊的，如果 $e \le x+m$，有些原来在 $[s,e]$ 中且是前 $m$ 大的数可能仍在 $[s,e]$ 中，但是显然的越小越前面，所以结论仍然成立。

利用这个结论，我们可以求出 $[s,s+l-1]$ 中的数字之和以及 $[s,s+r-1]$ 中的数字之和，相减即为答案。用主席树维护即可。

代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define IOS ios::sync_with_stdio(false);cin.tie(0);cout.tie(0)
#define endl '\n'
const int N=1e6+5;
int n,m,a[N],b[N];
int num[N*40],ls[N*40],rs[N*40];
int rt[N],cnt;
int val[N*40];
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
	num[x]=num[lx]+1;
	val[x]=val[lx]+b[pos];
	ls[x]=ls[lx];
	rs[x]=rs[lx];
	if(l==r)return;
	int mid=l+r>>1;
	if(pos<=mid)add(ls[x],ls[lx],l,mid,pos);
	else add(rs[x],rs[lx],mid+1,r,pos);
	return;
}
int query(int lx,int rx,int l,int r,int k){
	if(!k)return 0;
	if(num[rx]-num[lx]<=k)return val[rx]-val[lx];
	if(l==r)return min(k,num[rx]-num[lx])*b[l];
	int mid=l+r>>1;
	int res=0,lnum=num[ls[rx]]-num[ls[lx]];
	if(lnum>=k)return query(ls[lx],ls[rx],l,mid,k);
	else{
		res=query(ls[lx],ls[rx],l,mid,k);
		res+=query(rs[lx],rs[rx],mid+1,r,k-lnum);
	}
	return res;
}
signed main(){
	IOS;
	cin>>n>>m;
	for(int i=1;i<=n;++i){
		cin>>a[i];
		b[i]=a[i];
	}
	sort(b+1,b+n+1);
	int len=unique(b+1,b+n+1)-b-1;
	for(int i=1;i<=n;++i)a[i]=lower_bound(b+1,b+len+1,a[i])-b;
	build(rt[0],1,len);
	for(int i=1;i<=n;++i)add(rt[i],rt[i-1],1,len,a[i]);
	for(int i=1;i<=m;++i){
		int s,e,k,l,r;
		cin>>s>>e>>k>>l>>r;
		if(s>e)swap(s,e);
		if(l>r)swap(l,r);
		cout<<query(rt[s-1],rt[min(s+r-1+k,e)],1,len,r)-query(rt[s-1],rt[min(s+l-2+k,e)],1,len,l-1)<<endl;
	}
	return 0;
}
```
[记录](https://www.luogu.com.cn/record/242569428)。
