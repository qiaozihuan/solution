~~做这道题的人好少啊，吓得我以为这道题难死了。QWQ~~

~~但是这个蒟蒻不会二分而调了几个小时。QWQ~~

## 前言

前置芝士：[主席树在线求区间内不同数字的个数](https://www.luogu.com.cn/problem/P1972)

~~虽然但是我这道题主席树没卡过去。QWQ~~

建议用主席树过了（或保证思路正确）上面的题再来做这道题。

## 正文

看到这道题一串~~辣么长的~~式子，肯定是要推一下式子。

首先看 $F(L,c)$ 和 $F(L,c+1)$ 这两个东西，不难发现，$F(L,c+1)$ 一定比 $F(L,c)$ 大 $1$，或者相等。所以我们可以得出一个结论，一个区间的右端点不断右移，这个区间中不同的数的个数将以一个一个的速度增加（也可能不加）。那么对于 $G(F(L,c),F(L,c+1),⋯,F(L,d))$（这里的 $L$ 固定），$F(L,c)$ 的右端点右移到 $F(L,d)$ 的过程中值增加了多少，这个 $G$ 函数的值就是多少。所以整个式子就可以转换为：

$$\sum\limits_{L=a}^b[e \le F(L,d)-F(L,c)+1 \le f]$$

现在来看 $F(L,d)-F(L,c)+1$，当 $[L,d]$ 和 $[L,c]$ 的左端点不断右移，$F(L,d)$ 和 $F(L,c)$ 变化情况有三种：

> 1. $F(L,d)$ 和 $F(L,c)$ 都不变。
>
> 2. $F(L,d)$ 不变，$F(L,c)$ 减 $1$。
>
> 3. $F(L,d)$ 和 $F(L,c)$ 都减 $1$。

结合起来，可以发现，$F(L,d)-F(L,c)+1$ 的值变化是不下降的，符合单调性。

那就可以对其进行二分，找到第一个 $F(L,d)-F(L,c)+1$ 的值大于等于 $e$ 的 $L_1$，找到第一个 $F(L,d)-F(L,c)+1$ 小于等于 $f$ 的 $L_2$，那么答案就是 $L_2-L_1+1$。

在二分的过程中需要判断是将二分中的右端点左移还是将左端点右移，这里只需求出 $F(L,d)-F(L,c)+1$ 的值就行了，而求这个式子就需要用主席树在线求了。

具体的来看代码吧。

```cpp
#include<bits/stdc++.h>
#define XD 114514
#define MAXN 300010
using namespace std;
int n,q;
map<int,int> m;
struct tree{
	int l,r,val;
} t[MAXN*90];
int top[MAXN],cnt;
int modify(int x,int l,int r,int k){
	int nem=++cnt;
	t[nem]=t[x];t[nem].val++;
	if(l==r) return nem;
	int mid=l+r>>1;
	if(k<=mid) t[nem].l=modify(t[x].l,l,mid,k);
	else t[nem].r=modify(t[x].r,mid+1,r,k);
	return nem;
}
int query(int x,int y,int l,int r,int k){
	if(l==r or r<=k) return t[y].val-t[x].val;
	int mid=l+r>>1;
	if(k<mid) return query(t[x].l,t[y].l,l,mid,k);
	else if(k==mid) return t[t[y].l].val-t[t[x].l].val;
	else return t[t[y].l].val-t[t[x].l].val+query(t[x].r,t[y].r,mid+1,r,k);
}
int cab[MAXN],last,a,b,c,d,e,f;
int search(int x){
	int nem1,nem2;
	nem1=query(top[x-1],top[d],0,n,x-1);
	nem2=query(top[x-1],top[c],0,n,x-1);
	return nem1-nem2+1;
}
int solve(){
	if(f<search(a) or search(b)<e) return 0;
	int l=a,r=b,ans1=b;
	while(l<=r){
		int mid=l+r>>1;
		if(e<=search(mid)) r=mid-1,ans1=mid;
		else l=mid+1;
	}
	int ll=a,rr=b,ans2=b;
	while(ll<=rr){
		int mid=ll+rr>>1;
		if(search(mid)<=f) ll=mid+1,ans2=mid;
		else rr=mid-1;
	}
	return ans2-ans1+1;
}
int main(){
	ios::sync_with_stdio(false);
	cin>>n>>q;
	for(int i=1;i<=n;i++){
		int nem;
		cin>>nem;
		if(m.count(nem)) top[i]=modify(top[i-1],0,n,m[nem]);
		else top[i]=modify(top[i-1],0,n,0);
		m[nem]=i;
	}
	while(q--){
		for(int i=1;i<=4;i++){
			cin>>cab[i];cab[i]=(cab[i]+last)%n+1;
		} 
		sort(cab+1,cab+5);
		a=cab[1];b=cab[2];c=cab[3];d=cab[4];
		cin>>e>>f;
		last=solve();
		cout<<last<<"\n";
	}
	return 0;
}
```

#### 其他的一些注意事项

1. 将询问的解密时的式子是 $(a'+last) \bmod n+1$，而不是 $(a'+last) \bmod (n+1)$。

2. 二分时要特殊判断本来所有的 $F(L,d)-F(L,c)+1$ 都不在 $[e,f]$ 的范围内。

3. 在用 `map` 时如果 `map` 的某个下标没有存值，在插入主席树中前最好先判断一下。

4. 二分时 $l,r$ 和 $ll,rr$ 不要弄混，~~我就是在这里错了，然后调了好久。QWQ~~
