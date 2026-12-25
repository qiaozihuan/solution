分享一个骇人听闻的做法。时空复杂度单 $\log$。

---

求出 $k_r$ 是最大的位置满足 $k_r\sim r$ 可以被删空。这个用一个栈扫一遍就能做到。

然后令 $A_{l,r}$ 表示这个区间的答案。

如果 $l \leq k_r$，那么 $A_{l,r}=A_{l,k_r-1}$。

否则 $A_{l,r}=A_{l,r-1}+1$。

**然后就是精髓了。我们用主席树对于一个 $r$ 维护所有 $l$ 的答案。**

**然后操作相当于把 $k_r-1$ 这个版本的一段前缀和 $r-1$ 这个版本中间一段拼在一起得到 $r$ 这个版本的答案。**

**然后再打上加法标记（或者转差分）。这一切都可以用主席树做到。**

细节见代码吧。空间消耗有点大……

```cpp
#include <bits/stdc++.h>
#define ull unsigned long long
#define FAST ios::sync_with_stdio(0);cin.tie(0);cout.tie(0)
#define TIAO cout << fixed << setprecision(15)
using namespace std;
/*
When we've done it all, Besides,
we've ever given all each other heart and faith
All the morning we will see
As ever, be my love, you'll ever be the one forevermore
oh,and this code is by qqqaaazzz.

very cool.
*/
int n,q;
int c[1000010];
ull base = 12357123571235712357;
ull prv[1000010],stk[1000010],top;
ull my[1000010];
vector<pair<int,int> >Z[1000010];
int M[1000010];
int tot[1000010];

int ls[60000010],rs[60000010],sum[60000010];//允许 60 倍常数
int idx;
int A[1000010];

int getnode(){
	return ++idx;
}
void pushup(int d){
	sum[d]=sum[ls[d]]+sum[rs[d]];
}

void build(int d,int l,int r){
	if(l==r)return;
	int mid=(l+r)/2;
	ls[d]=getnode();
	rs[d]=getnode();
	build(ls[d],l,mid);
	build(rs[d],mid+1,r);
	pushup(d);
}
void hua(int d,int l,int r,int od1,int od2,int mid,int add){
	if(l==r){
		sum[d]=(l<=mid?sum[od1]:sum[od2]);
		if(l==mid)sum[d]--;
		if(l==add)sum[d]++;
		return;//单纯的棍木也有可能 
	}
	int M=(l+r)/2;
	if(l<=mid&&mid<=M||l<=add&&add<=M){
		ls[d]=getnode();
		hua(ls[d],l,M,ls[od1],ls[od2],mid,add);
	}
	else ls[d]=(M<=mid?ls[od1]:ls[od2]);
	
	if(M+1<=mid&&mid<=r||M+1<=add&&add<=r){
		rs[d]=getnode();
		hua(rs[d],M+1,r,rs[od1],rs[od2],mid,add);
	}
	else rs[d]=(r<=mid?rs[od1]:rs[od2]);
	pushup(d);
}
int query(int d,int L,int R,int l,int r){
	if(d==0||L>r||R<l)return 0;
	if(L>=l&&R<=r)return sum[d];
	int mid=(L+R)/2;
	return query(ls[d],L,mid,l,r)+query(rs[d],mid+1,R,l,r); 
}

signed main()
{
    FAST;
	cin>>n>>q;
	for(int i=1;i<=n;i++)cin>>c[i];
	map<ull,int>mp;
	mp[0]=0;
	for(int i=1;i<=n;i++){
		if(top&&stk[top]==c[i]){
			--top;
		}
		else{
			++top;
			stk[top]=c[i];
			prv[top]=prv[top-1]*base+c[i];
		}
		my[i]=prv[top];
		
		if(mp.find(my[i])!=mp.end())M[i]=mp[my[i]]+1;
		mp[my[i]]=i;
	}
	//离线是肯定的。
	for(int i=1;i<=q;i++){
		int l,r;
		cin>>l>>r;
		Z[r].push_back({l,i});
	}
	//维护答案数组……
	A[0]=getnode();
	build(A[0],1,n);
	
	for(int i=1;i<=n;i++){
		A[i]=getnode();
		hua(A[i],1,n,(M[i]?A[M[i]-1]:0),A[i-1],M[i],i);
		for(auto j : Z[i]){
			tot[j.second]=query(A[i],1,n,j.first,n);
		}
	}
	for(int i=1;i<=q;i++)cout<<tot[i]<<"\n";
	return 0;
}
```
