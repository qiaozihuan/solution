首先考虑有解。

$n=m$ 显然。

两个序列同构显然。

然后考虑 $n=2$ 时，显然无法操作。

$n=3$ 时我们尝试操作发现受到限制，进一步的，我们只能选取两种区间，总共进行两张有用的操作，分别等价于左移和右移，随便判断即可。

$n>3$ 尝试构造。

考虑从第一个数开始找到了一个位置，这个位置不是在最后一个就可以连着后面一块移动过来。

如果是最后一个，但是当前还没有扫到倒数第二个，那就把倒数第二个之前（含）还没对应上的整个连续段移到最右边。

如果是最后一个，并且扫到了倒数第二个，根据前面每扫到一个至多一次操作，此时还剩两次，考虑这次进行后之后自然不用做了。

可以把倒数第二个之前（含）的前缀拿到最右边，然后在把这时候的第二个到倒数第二个拿到最左边就可以了。

这样就有 $85$。

但是这个题很不好，构造题竟然对我复杂度有多项式以外的要求。

考虑怎么维护。

其实就是类似链表。

但是发现剩余的数其实总是原先这些数在剩余位置的循环移位。

考虑维护循环移位的头，然后因为支持删除已经弄完的数，所以树状数组维护单点减一，区间求和。

然后查询下一个数就用并查集实现即可。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int a[1000009];
int b[1000009];
map<int,int> mp; 
struct st{
	int l,r,k;
};
vector<st> v;
vector<int> sb[50009];
int h[50009];
int vis[50009];
int n,m;
int getfa(int t){
	if(t>n){
		return getfa(1);
	}
	if(vis[t]==t){
		return t;
	}
	return vis[t]=getfa(vis[t]);
}
struct szsz{
	int f[50009];
	int lowbit(int t){
		return t&(-t);
	}
	void clear(){
        for(int i=1;i<=n;i++){
            f[i]=0;
        }
		for(int i=1;i<=n;i++){
			f[i]++;
			if(i+lowbit(i)<=n)
			f[(i+lowbit(i))]+=f[i];
		}
	}
	void er(int t){
		while(t<=n){
			f[t]--;
			t+=lowbit(t);
		}
	}
	int qq(int t){
		int ans;
		ans=0;
		while(t){
			ans+=f[t];
			t-=lowbit(t);
		}
		return ans;
	}
	int query(int zz,int x){
		if(x>=zz){
			return qq(x)-qq(zz-1);
		}
		return qq(n)-qq(zz-1)+qq(x);
	}
}f;
inline void _main(){
	
	cin>>n>>m;
    mp.clear();
	for(int i=1;i<=n;i++){
		cin>>a[i];
		mp[a[i]]++;
	}
	bool fl;
	fl=0;
	for(int i=1;i<=m;i++){
		cin>>b[i];
		mp[b[i]]--;
		if(mp[b[i]]<0){
			fl=1;
		}
		
	}
	if(n!=m){
		cout<<-1<<endl;
		return;
	}
	if(fl){
		cout<<-1<<endl;
		return;
	}
	fl=0;
	for(int i=1;i<=n;i++){
		if(a[i]!=b[i]){
			fl=1;
		}
		vis[i]=i;
	}
    vis[n+1]=n+1;
	if(!fl){
		cout<<0<<endl;
		return;
	}
	if(n==2){
		cout<<-1<<endl;
		return;
	}
	if(n==3){
		for(int i=1;i<=3;i++){
			swap(a[1],a[3]),swap(a[2],a[3]);
			if(a[1]==b[1]&&a[2]==b[2]&&a[3]==b[3]){
				cout<<1<<endl;
				if(i==1){
					cout<<"1 2 1"<<endl;
					return;
				}else{
					cout<<"2 3 0"<<endl;
					return;
				}
			}
		}
		cout<<-1<<endl;
		return;
	}
	v.clear();
	f.clear();
	for(int i=1;i<=50000;i++){
		sb[i].clear();
		h[i]=0;
	}
	for(int i=1;i<=n;i++){
		sb[a[i]].push_back(i);
	}
	int zz;
	zz=1;
	for(int i=1;i<n;i++){//i~n
		int c;
		c=sb[b[i]][h[b[i]]++];
		if(c==zz){
			vis[c]=c%n+1;
			zz=getfa(c+1);
			f.er(c);
			continue;
		}
		int gg;
		gg=f.query(zz,c)+i-1;
		if(gg!=n){
			
			v.push_back({gg,n,i-1});
			f.er(c);
            
			zz=getfa(c+1);vis[c]=c%n+1;
			continue;
		}
		if(i<n-1){
			v.push_back({i,n-1,i});
			f.er(c);
            vis[c]=c%n+1;
			continue;
		}
		v.push_back({1,n-1,1});
		v.push_back({2,n-1,0});
		break;
	}
	cout<<v.size()<<endl;
	for(int i=0;i<v.size();i++){
		cout<<v[i].l<<" "<<v[i].r<<" "<<v[i].k<<endl;
	}
}
signed main(){
	std::ios::sync_with_stdio(0);
	int t,c;
	cin>>t>>c;
	while(t--){
		_main();
	}
	return 0;
}
```
