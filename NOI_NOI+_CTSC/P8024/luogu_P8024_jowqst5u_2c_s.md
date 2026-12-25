[题目传送门](https://www.luogu.com.cn/problem/P8024)

## 思路

线段树。

操作一：区间加。

操作二：区间中的每一个数更改为这个数和给定数的最小值。

操作三：区间中的每一个数更改为这个数和给定数的最大值（如果种的树更矮就露不出头）。

操作四：求区间最大值。

于是线段树中就维护了这些变量：

``l``：线段左端点。

``r``：线段右端点。

``ma``：线段最大值。

``tpl``：区间加的 lazytag。

``tma``：区间更改最大值的 lazytag。

``tmi``：区间更改最小值的 lazytag。

```cpp
#define ll long long
const int N=5e5+10;
const ll inf=1e18;//定义极大值，后面要用。
int n,q;
struct node{
	int l,r;
	ll tpl,tmi,tma,ma;
}tr[N<<2];//记得开 4 倍空间。
```

### 1. 建树

和普通线段树相差无几。注意 ``tma`` 和 ``tmi`` 分别取极小值、极大值，方便比大小。

```cpp
void build(int i,int l,int r){
	tr[i].l=l;
	tr[i].r=r;
	tr[i].tmi=inf;
	tr[i].tma=-inf;
	if(l==r){
		cin>>tr[i].ma;
		return ;
	}
	int mid=l+r>>1;
	build(i<<1,l,mid);
	build(i<<1|1,mid+1,r);
	tr[i].ma=max(tr[i<<1].ma,tr[i<<1|1].ma);//上传最大值。
	return ;
}
```

### 2. 区间加（拔高）操作

加的时候不仅要对 ``tpl`` 和 ``ma`` 进行增加，还要对 ``tma`` 和 ``tmi`` 进行增加。（树都长高了，砍或种的是不是会变化呢？）不过记得如果没有标记就不要增加了，避免出问题。

```cpp
void makep(int i,ll k){//5. 要用。
	tr[i].tpl+=k;
	if(tr[i].tmi!=inf)tr[i].tmi+=k;//有标记再加。
	if(tr[i].tma!=-inf)tr[i].tma+=k;
	tr[i].ma+=k;
	return ;
}
void pls(int i,int l,int r,ll k){
	if(l<=tr[i].l&&tr[i].r<=r){
		makep(i,k);
		return ;
	}
	pushdown(i);//见 5.
	int mid=tr[i].l+tr[i].r>>1;
	if(l<=mid)pls(i<<1,l,r,k);
	if(mid<r)pls(i<<1|1,l,r,k);
	tr[i].ma=max(tr[i<<1].ma,tr[i<<1|1].ma);//更新最大值。
	return ;
}
```

### 3. 区间更改较小值（砍树）操作

这个也很容易，不过记得在对 ``ma`` 和 ``tmi`` 进行操作的同时也要更改 ``tma``。（树被砍了是不是种下后能看见的更多了呢？）这时不用分类讨论，因为如果没有标记，``tma`` 是极小值，不会受影响。

```cpp
void maked(int i,ll k){//5. 要用。
	tr[i].tmi=min(tr[i].tmi,k);
	tr[i].ma=min(tr[i].ma,k);
	tr[i].tma=min(tr[i].tma,k);
	return ;
}
void del(int i,int l,int r,ll k){
	if(l<=tr[i].l&&tr[i].r<=r){
		maked(i,k);
		return ;
	}
	pushdown(i);//见 5.
	int mid=tr[i].l+tr[i].r>>1;
	if(l<=mid)del(i<<1,l,r,k);
	if(mid<r)del(i<<1|1,l,r,k);
	tr[i].ma=max(tr[i<<1].ma,tr[i<<1|1].ma);//更新最大值。
	return ;
}
```

### 4. 区间更改较大值（种树）操作

和上面一部分相似，也要同时更改三个变量。（种上更高的树了是不是砍的会更多呢？）

```cpp
void makea(int i,ll k){//5. 要用。
	tr[i].tma=max(tr[i].tma,k);
	tr[i].ma=max(tr[i].ma,k);
	tr[i].tmi=max(tr[i].tmi,k);
	return ;
}
void add(int i,int l,int r,ll k){
	if(l<=tr[i].l&&tr[i].r<=r){
		makea(i,k);
		return ;
	}
	pushdown(i);//见 5.
	int mid=tr[i].l+tr[i].r>>1;
	if(l<=mid)add(i<<1,l,r,k);
	if(mid<r)add(i<<1|1,l,r,k);
	tr[i].ma=max(tr[i<<1].ma,tr[i<<1|1].ma);//更新最大值。
	return ;
}
```

### 5. ``pushdown`` 下传懒标记

只要在子线段上分别进行对应操作即可。传完别忘清零。

```cpp
void pushdown(int i){
	if(tr[i].tpl){
		makep(i<<1,tr[i].tpl);//见 2.
		makep(i<<1|1,tr[i].tpl);
		tr[i].tpl=0;
	}
	if(tr[i].tmi!=inf){
		maked(i<<1,tr[i].tmi);//见 3.
		maked(i<<1|1,tr[i].tmi);
		tr[i].tmi=inf;
	}
	if(tr[i].tma!=-inf){
		makea(i<<1,tr[i].tma);//见 4.
		makea(i<<1|1,tr[i].tma);
		tr[i].tma=-inf;
	}
	return ;
}
```

### 6. 区间查询最大值

没有任何坑点的一部分，直接放代码了。

```cpp
ll query(int i,int l,int r){
	if(l<=tr[i].l&&tr[i].r<=r)return tr[i].ma;
	pushdown(i);//见 5.
	int mid=tr[i].l+tr[i].r>>1;
	ll res=-inf;//找最大值，记得赋极小值为初值。
	if(l<=mid)res=max(res,query(i<<1,l,r));
	if(mid<r)res=max(res,query(i<<1|1,l,r));
	return res;
}
```

### 7. 主函数

也没任何坑点，直接放代码。

```cpp
signed main(){
	cin>>n>>q;
	build(1,1,n);//见 1.
	while(q--){
		int op,l,r;
        cin>>op>>l>>r;
		if(op==1){
			ll k;
            cin>>k;
			pls(1,l,r,k);//见 2.
		}
		if(op==2){
			ll k;
            cin>>k;
			del(1,l,r,k);//见 3.
		}
		if(op==3){
			ll k;
            cin>>k;
			add(1,l,r,k);//见 4.
		}
		if(op==4)cout<<query(1,l,r)<<"\n";//见 6.
	}
	return 0;
}
```

## 完整代码

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=5e5+10;
const ll inf=1e18;
int n,q;
struct node{
	int l,r;
	ll tpl,tmi,tma,ma;
}tr[N<<2];
void build(int i,int l,int r){
	tr[i].l=l;
	tr[i].r=r;
	tr[i].tmi=inf;
	tr[i].tma=-inf;
	if(l==r){
		cin>>tr[i].ma;
		return ;
	}
	int mid=l+r>>1;
	build(i<<1,l,mid);
	build(i<<1|1,mid+1,r);
	tr[i].ma=max(tr[i<<1].ma,tr[i<<1|1].ma);
	return ;
}
void makep(int i,ll k){
	tr[i].tpl+=k;
	if(tr[i].tmi!=inf)tr[i].tmi+=k;
	if(tr[i].tma!=-inf)tr[i].tma+=k;
	tr[i].ma+=k;
	return ;
}
void maked(int i,ll k){
	tr[i].tmi=min(tr[i].tmi,k);
	tr[i].ma=min(tr[i].ma,k);
	tr[i].tma=min(tr[i].tma,k);
	return ;
}
void makea(int i,ll k){
	tr[i].tma=max(tr[i].tma,k);
	tr[i].ma=max(tr[i].ma,k);
	tr[i].tmi=max(tr[i].tmi,k);
	return ;
}
void pushdown(int i){
	if(tr[i].tpl){
		makep(i<<1,tr[i].tpl);
		makep(i<<1|1,tr[i].tpl);
		tr[i].tpl=0;
	}
	if(tr[i].tmi!=inf){
		maked(i<<1,tr[i].tmi);
		maked(i<<1|1,tr[i].tmi);
		tr[i].tmi=inf;
	}
	if(tr[i].tma!=-inf){
		makea(i<<1,tr[i].tma);
		makea(i<<1|1,tr[i].tma);
		tr[i].tma=-inf;
	}
	return ;
}
void pls(int i,int l,int r,ll k){
	if(l<=tr[i].l&&tr[i].r<=r){
		makep(i,k);
		return ;
	}
	pushdown(i);
	int mid=tr[i].l+tr[i].r>>1;
	if(l<=mid)pls(i<<1,l,r,k);
	if(mid<r)pls(i<<1|1,l,r,k);
	tr[i].ma=max(tr[i<<1].ma,tr[i<<1|1].ma);
	return ;
}
void del(int i,int l,int r,ll k){
	if(l<=tr[i].l&&tr[i].r<=r){
		maked(i,k);
		return ;
	}
	pushdown(i);
	int mid=tr[i].l+tr[i].r>>1;
	if(l<=mid)del(i<<1,l,r,k);
	if(mid<r)del(i<<1|1,l,r,k);
	tr[i].ma=max(tr[i<<1].ma,tr[i<<1|1].ma);
	return ;
}
void add(int i,int l,int r,ll k){
	if(l<=tr[i].l&&tr[i].r<=r){
		makea(i,k);
		return ;
	}
	pushdown(i);
	int mid=tr[i].l+tr[i].r>>1;
	if(l<=mid)add(i<<1,l,r,k);
	if(mid<r)add(i<<1|1,l,r,k);
	tr[i].ma=max(tr[i<<1].ma,tr[i<<1|1].ma);
	return ;
}
ll query(int i,int l,int r){
	if(l<=tr[i].l&&tr[i].r<=r)return tr[i].ma;
	pushdown(i);
	int mid=tr[i].l+tr[i].r>>1;
	ll res=-inf;
	if(l<=mid)res=max(res,query(i<<1,l,r));
	if(mid<r)res=max(res,query(i<<1|1,l,r));
	return res;
}
signed main(){
	cin>>n>>q;
	build(1,1,n);
	while(q--){
		int op,l,r;
        cin>>op>>l>>r;
		if(op==1){
			ll k;
            cin>>k;
			pls(1,l,r,k);
		}
		if(op==2){
			ll k;
            cin>>k;
			del(1,l,r,k);
		}
		if(op==3){
			ll k;
            cin>>k;
			add(1,l,r,k);
		}
		if(op==4)cout<<query(1,l,r)<<"\n";
	}
	return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/165253814)
