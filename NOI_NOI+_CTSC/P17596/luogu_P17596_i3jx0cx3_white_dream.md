两只 $\log$ 过去了，赛后发现标程是一只 $\log$，想了一下确实可以。

考虑单次计算答案。

我们考虑当前所有数或起来是 $o$，从高位到低位比对 $o$ 和 $k$。同时维护答案 $t$。

如果这一位相同就不用管。

如果这一位 $o$ 厉害就直接返回答案。

否则考虑怎么让 $o$ 这一位变大。

考虑高位没用，都去掉。

假设这是 $2^i$ 这一位。

剩下的数排序，选择最大的，把它变为 $2^i$ 即可，同时增加 $t$ 大小，更新 $o$。

复杂度 $O(nq\log V)$。

我们考虑怎么处理多次询问。

发现可以预处理一些东西，我们声称我们处理过程中有一些共同点。

考虑去掉某些高位之后所有数排序的结果处理出来。

然后我们要支持所有数加 $t$ 后的最大值。

我们考虑去掉前面高位本质是对一个东西取模，排序后无论增加多少，取模后仍为原先的循环移位，可以二分找最大值。

另外我们需要更新 $o$，但是注意到其实必然是把某个数变为 $2^i$，我们只关心低位的 $o$。

对于每个 $i$，有 $n$ 种改变办法。

但是仍然不会算。

考虑从低位继承状态，接着只需要处理本位即可。

每个数变成 $2^i$，找到它上一个不同数判断即可。

于是我们就能维护，复杂度 $O((n+q)\log n\log V)$。

我们发现难以通过。

考虑排序也可以从低位排序结果继承，来做到一只 $\log$，然后就能通过，单词询问瓶颈在于二分找最大值，如果某一位修改后记录一下低位对应谁，其实不需要二分，做到一只 $\log$，不过我没写这个。

于是我代码复杂度 $O(n\log V+q\log n\log V)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int O;
int n;
struct st{
	pair<int,int> a[300009]; 
}f[60];
int B;
bool cmp(pair<int,int> x,pair<int,int> y){
	return (x.first&((1ll<<(B+1))-1))<(y.first&((1ll<<(B+1))-1));
}
pair<int,int> g[300009];
void _main(){
	int lst;
	lst=0;
	int q;
	cin>>n;
	cin>>q;
	int co;
	co=0;
	for(int i=0;i<n;i++){
		cin>>f[0].a[i].first;
		co|=f[0].a[i].first;
		f[0].a[i].second=0;
	}
	for(B=0;B<60;B++){
		if(B)
		for(int i=0;i<n;i++){
			f[B].a[i]=f[B-1].a[i];
		}
		int inn;
		inn=0;
		for(int i=0;i<n;i++){
			if(!(f[B].a[i].first&(1ll<<B))){
				g[++inn]=f[B].a[i];
			}
		}
		for(int i=0;i<n;i++){
			if((f[B].a[i].first&(1ll<<B))){
				g[++inn]=f[B].a[i];
			}
		}
		for(int i=0;i<n;i++){
			f[B].a[i]=g[i+1];
		}
		//sort(f[B].a,f[B].a+n,cmp);
		bool fl;
		fl=0;
		for(int i=1;i<n;i++){
			if((f[B].a[i].first&((1ll<<(B+1))-1))!=(f[B].a[i-1].first&((1ll<<(B+1))-1))){
				fl=1;
			}
		}
		if(!fl){
			continue;
		}
		int zz;
		zz=n-1;
		while((f[B].a[0].first&((1ll<<(B+1))-1))==(f[B].a[zz].first&((1ll<<(B+1))-1))){
			zz--;
		}
		for(int i=0;i<n;i++){
			int dt;
			dt=(1ll<<(B+1))-(f[B].a[i].first&((1ll<<(B+1))-1));
			while((f[B].a[i].first&((1ll<<(B+1))-1))!=(f[B].a[(zz==n-1?0ll:zz+1)].first&((1ll<<(B+1))-1))){
				zz++;
				if(zz>=n)
				zz-=n;
			}
			f[B].a[i].second+=((f[B].a[zz].first+dt)&(1ll<<(B)));
		}
	}
	while(q--){
		int k;
		cin>>k;
		k^=(O*lst);
		int t;
		t=0;
		int o;
		o=co;
		for(int j=59;j>=0;j--){
			if((o&(1ll<<j))>(k&(1ll<<j))){
				break;
			}
			if((o&(1ll<<j))==(k&(1ll<<j))){
				continue;
			}
			//cout<<j<<" "<<o<<" "<<k<<endl;
			int l,r;
			l=0,r=n-1;
			while(l<r){
				int mid;
				mid=l+r+1;
				mid>>=1;
				if(((f[j].a[0].first+t)&((1ll<<(j+1))-1))<=((f[j].a[mid].first+t)&((1ll<<(j+1))-1))){
					l=mid;
				}else{
					r=mid-1;
				}
			}
			o=f[j].a[l].second;
			t+=(1ll<<j)-((f[j].a[l].first+t)&((1ll<<(j+1))-1));
		}
		lst=t;
		cout<<lst<<" ";
	}
	cout<<"\n";
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int t;
	cin>>t>>O;
	while(t--){
		_main();
	}
	return 0;
} 
```
