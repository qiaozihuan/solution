C1 是一个很平凡的题，我们考虑借鉴做法。

首先所有灯全按亮，查一遍，如果俩灭的，开始查询。

如果没亮的再按灭，此时一定俩亮的。

这两种情况本质相同。

考虑一块或者分别二分，不超过 $18$ 次。

一块二分可以更少。

考虑只有一个灭的，先找出来，$9$ 次。

然后发现需要两边分别按灭，然后查询，总共 $11$ 次。

这就爆了一次。

考虑两边分别按亮一看就很不优秀。

其实我们只需要规避掉原先的即可。

所以考虑不两边分别按亮，而是整体按灭，然后那个不确定，但是每次询问的时候我们不一定必须要问左半段，而是可以问右半段，于是每次询问两个中选一个不包含的问即可。

```cpp
#include<bits/stdc++.h>
//#define int long long
using namespace std;
inline pair<int,int> light(int l,int r,int z){
	if(l==r){
		return {l,0};
	}
	int mid;
	mid=l+r;
	mid>>=1;
	cout<<"2 "<<l<<" "<<mid<<endl;
	int x;
	cin>>x;
	int c;
	c=mid-l+1-x;
	if(c==z){
		return light(l,mid,z);
	}
	if(c==0){
		return light(mid+1,r,z);
	}
	pair<int,int> u,v;
	u=light(l,mid,1);
	v=light(mid+1,r,1);
	return {u.first,v.first};
}
inline pair<int,int> black(int l,int r,int z){
	if(l==r){
		return {l,0};
	}
	int mid;
	mid=l+r;
	mid>>=1;
	cout<<"2 "<<l<<" "<<mid<<endl;
	int x;
	cin>>x;
	int c;
	c=x;
	if(c==z){
		return black(l,mid,z);
	}
	if(c==0){
		return black(mid+1,r,z);
	}
	pair<int,int> u,v;
	u=black(l,mid,1);
	v=black(mid+1,r,1);
	return {u.first,v.first};
}
int c;
inline int query(int l,int r){//black
	if(l==r){
		return l;
	}
	int u,v;
	u=l,v=((l+r)>>1);
	if(u<=c&&c<=v){
		u=v+1,v=r;
	}
	cout<<"2 "<<u<<" "<<v<<endl;
	int x;
	cin>>x;
	if(x){
		return query(u,v);
	}
	return l==u?query(v+1,r):query(l,u-1);
}
inline void _main(){
	int n;
	cin>>n;
	cout<<"1 1 "<<n<<endl;
	cout<<"2 1 "<<n<<endl;
	int x;
	cin>>x;
	if(x==n-2){
		pair<int,int> p;
		p=light(1,n,2);
		cout<<"3 "<<p.first<<" "<<p.second<<endl;
	}else if(x==n){
		cout<<"1 1 "<<n<<endl;
		pair<int,int> p;
		p=black(1,n,2);
		cout<<"3 "<<p.first<<" "<<p.second<<endl;
	}else{
		int l,r;
		l=1,r=n;
		while(l<r){
			int mid;
			mid=l+r;
			mid>>=1;
			cout<<"2 "<<l<<" "<<mid<<endl;
			int x;
			cin>>x;
			if(x!=mid-l+1){
				r=mid;
			}else{
				l=mid+1;
			}
		}
		c=l;
		cout<<"1 1 "<<n<<endl;
		int d;
		d=query(1,n);
		cout<<"3 "<<c<<" "<<d<<endl;
	}
}
signed main(){
	int t;
	cin>>t;
	while(t--){
		_main();
	}
	return 0;
}
```
