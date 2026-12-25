首先考虑每次肯定从左括号到右括号或者反过来。

考虑左括号记作 $1$，否则 $-1$，做前缀和，左跳到右时下面前缀和减一，否则加一。

于是我们发现一个点下的前缀和是在两个值之间来回变动。

$x=y$ 时答案为 $0$。

考虑 $x$ 到 $y$，不妨 $x<y$。

$x$ 到 $y$ 之间如果有前缀和特别小或者 $x$ 和 $y$ 下的前缀和不对应，那就是不合法。

如果 $x$ 到 $y$ 合法，答案为 $1$。

否则因为它们对应而且中间的前缀和不是特别小，于是 $x$ 和 $y$ 不分别为左和右。

考虑 $x$ 是右括号则需要向左跳一个合法括号序列，$y$ 左括号同理。

然后如果都能跳那么必然有解。

问题是我们很懒，懒得判断对应以及前缀和，细节很多。

于是就是判断二者括号，然后分讨需要向一边调，判定中间部分是否合法即可。

线段树容易维护区间括号合法性以及区间前缀和最小值来判定是否能跳。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define endl "\n"
const int mod=998244353;
bool a[1000009];
struct st{
	int l,r;
	int sum;
	bool laz;
	int ans0,ans1;
	pair<int,int> p0,p1;
}f[1000009];
st merge(st x,st y){
	st ans;
	ans.l=x.l,ans.r=y.r;
	ans.laz=0;
	ans.sum=x.sum+y.sum;
	ans.ans0=min(x.ans0,x.sum+y.ans0);
	ans.ans1=min(x.ans1,-x.sum+y.ans1);
	int g;
	g=min(x.p0.second,y.p0.first);
	x.p0.second-=g,y.p0.first-=g;
	ans.p0={x.p0.first+y.p0.first,x.p0.second+y.p0.second};
	g=min(x.p1.second,y.p1.first);
	x.p1.second-=g,y.p1.first-=g;
	ans.p1={x.p1.first+y.p1.first,x.p1.second+y.p1.second};
	return ans;
}
void tg(int t){
	f[t].laz^=1;
	swap(f[t].ans0,f[t].ans1);
	swap(f[t].p0,f[t].p1);
	f[t].sum*=-1;
}
void pushup(int t){
	if(f[t].l!=f[t].r){
		f[t]=merge(f[2*t],f[2*t+1]);
	}
}
void pushdown(int t){
	if(f[t].l!=f[t].r){
		if(f[t].laz){
			tg(2*t);
			tg(2*t+1);
		}
		f[t].laz=0;
	}
}
void build(int t,int l,int r){
	f[t].l=l,f[t].r=r;
	if(l==r){
		f[t].l=l,f[t].r=r;
		f[t].sum=(a[l]?1:-1);
		f[t].laz=0;
		f[t].ans0=(a[l]?1:-1);
		f[t].ans1=(a[l]?-1:1);
		f[t].p0=(a[l]?make_pair(0,1):make_pair(1,0));
		f[t].p1=(a[l]?make_pair(1,0):make_pair(0,1));
		return;
	}
	int mid;
	mid=f[t].l+f[t].r;
	mid>>=1;
	build(2*t,l,mid),build(2*t+1,mid+1,r);
	pushup(t);
}
void cg(int t,int l,int r){
	pushdown(t);
	if(f[t].l==l&&f[t].r==r){
		tg(t);
		
		return;
	}
	int mid;
	mid=f[t].l+f[t].r;
	mid>>=1;
	if(r<=mid){
		cg(2*t,l,r);
	}else if(l>mid){
		cg(2*t+1,l,r);
	}else{
		cg(2*t,l,mid),cg(2*t+1,mid+1,r);
	}
	pushup(t);
}
st query(int t,int l,int r){
	pushdown(t);
	if(f[t].l==l&&f[t].r==r){
		return f[t];
	}
	int mid;
	mid=f[t].l+f[t].r;
	mid>>=1;
	if(r<=mid){
		return query(2*t,l,r);
	}else if(l>mid){
		return query(2*t+1,l,r);
	}else{
		return merge(query(2*t,l,mid),query(2*t+1,mid+1,r));
	}
}
int qq(int t,int x){
	pushdown(t);
	if(f[t].l==f[t].r){
		return (f[t].sum<0?0:1);
	}
	int mid;
	mid=f[t].l+f[t].r;
	mid>>=1;
	if(x<=mid){
		return qq(2*t,x);
	}else{
		return qq(2*t+1,x);
	}
}
bool check(int l,int r){
	if(l>r){
		return 1;
	}
	st ans;
	ans=query(1,l,r);
	if(ans.p0.first==0&&ans.p0.second==0){
		return 1;
	}
	return 0;
}
int sm(int l,int r){
	if(l>r){
		return 0;
	}
	st ans;
	ans=query(1,l,r);
	return ans.sum;
}
int mi(int l,int r){
	if(l>r){
		return 10000000+7;
	}
	st ans;
	ans=query(1,l,r);
	return ans.ans0;
}
bool qa(int t){
	return qq(1,t);
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int n,q;
	cin>>n>>q;
	for(int i=1;i<=n;i++){
		char t;
		cin>>t;
		if(t=='('){
			a[i]=1;
		}else{
			a[i]=0;
		}
	}
	build(1,1,n);
	while(q--){
		int op;
		cin>>op;
		if(op==1){
			int l,r;
			cin>>l>>r;
			cg(1,l,r);
			continue;
		}
		int l,r;
		cin>>l>>r;
		if(l>r){
			swap(l,r);
		}
		if(l==r){
			cout<<0<<endl;
			continue;
		}
		if(check(l,r)){
			cout<<1<<endl;
			continue;
		}
		bool u,v;
		u=(min(mi(1,l-1),0ll)<=sm(1,l));
		v=(mi(r,n)<=0);
		int a1,a2;
		a1=qa(l),a2=qa(r);
		if(a1&&!a2){
			cout<<-1<<endl;
			continue;
		}
		if(a1&&a2){
			if(v&&check(l,r-1)){
				cout<<2<<endl;
			}else{
				cout<<-1<<endl;
			}
			continue;
		}
		if(!a1&&!a2){
			if(u&&check(l+1,r)){
				cout<<2<<endl;
			}else{
				cout<<-1<<endl;
			}
			continue;
		}
		if(check(l+1,r-1)&&u&&v){
			cout<<3<<endl;
			continue;
		}
		cout<<-1<<endl;
	}
	return 0;
}
```
