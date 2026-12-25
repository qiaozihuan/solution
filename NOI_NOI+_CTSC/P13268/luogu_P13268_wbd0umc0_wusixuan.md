招笑打表做法。

发现最终的答案形如 $Ai+Bj$，先把答案的 $A,B$ 的系数打出来一个表，程序如下

```cpp
	for(a=1;a<=15;a++) for(b=a;b<=15;b++){
		f[1]=0;
		for(int n=2;n<=50;n++){
			f[n]=1e9;
			for(int k=1;k<n;k++) 
				if(k!=n-1)f[n]=min(f[n],max(f[k]+b,f[n-k]+a));
				else f[n]=min(f[n],f[k]+a);
		}
		for(int n=1;n<=50;n++){
			cout<<n<<" "<<a<<" "<<b<<": ";
			for(int j=0;j*a<=f[n];j++) if((f[n]-j*a)%b==0){
				cout<<j<<"*"<<a<<"+"<<((f[n]-j*a)/b)<<"*"<<b<<endl;
				break;
			}
		}
	}
```

观察一下表的规律，只截取表中的一部分：

```echarts
1 14 15: 0*14+0*15
2 14 15: 1*14+0*15
3 14 15: 2*14+0*15
4 14 15: 1*14+1*15
5 14 15: 3*14+0*15
6 14 15: 2*14+1*15
7 14 15: 2*14+1*15
8 14 15: 1*14+2*15
9 14 15: 4*14+0*15
10 14 15: 3*14+1*15
11 14 15: 3*14+1*15
12 14 15: 3*14+1*15
13 14 15: 2*14+2*15
14 14 15: 2*14+2*15
15 14 15: 2*14+2*15
16 14 15: 1*14+3*15
17 14 15: 5*14+0*15
18 14 15: 4*14+1*15
19 14 15: 4*14+1*15
20 14 15: 4*14+1*15
21 14 15: 4*14+1*15
22 14 15: 3*14+2*15
23 14 15: 3*14+2*15
24 14 15: 3*14+2*15
25 14 15: 3*14+2*15
26 14 15: 3*14+2*15
27 14 15: 3*14+2*15
28 14 15: 2*14+3*15
29 14 15: 2*14+3*15
30 14 15: 2*14+3*15
31 14 15: 2*14+3*15
32 14 15: 1*14+4*15
33 14 15: 6*14+0*15
34 14 15: 5*14+1*15
35 14 15: 5*14+1*15
36 14 15: 5*14+1*15
37 14 15: 5*14+1*15
38 14 15: 5*14+1*15
39 14 15: 4*14+2*15
40 14 15: 4*14+2*15
41 14 15: 4*14+2*15
42 14 15: 4*14+2*15
43 14 15: 4*14+2*15
44 14 15: 4*14+2*15
45 14 15: 4*14+2*15
46 14 15: 4*14+2*15
47 14 15: 4*14+2*15
48 14 15: 4*14+2*15
49 14 15: 3*14+3*15
50 14 15: 3*14+3*15
```

发现系数的规律呈现出一个组合数，规律如下：设 $x=\lceil \log_2 n \rceil$，则 $A$，$B$ 的系数加起来为 $x$，设 $y=2^{x-1}$，$k$ 为满足 $y+\sum_{i=0}^k \binom{x-1}{k} \ge n$ 的最小 $k$，则 $A$ 的系数为 $x-k$，$B$ 的系数为 $k$。

发现这样是错的，这样求出来的数表随着 $n$ 的增大甚至不是单调递增，然而比对一下发现直接把这样的数表排序一下就得到了正确的数表。。

问题变成：对于 $i \ge 1$，$j \ge 0$，$Ai+Bj$ 这个数出现了 $\binom {i+j-1}{j}$ 次，最终答案就是第 $n-1$ 小。

考虑二分。判定答案是否 $\le mid$ 时，枚举 $j$，记 $y=\lfloor \frac{(mid-jB)}{A} \rfloor$，就得计算 $\sum_{i=1}^{y} \binom{i+j-1}{j}$，组合意义一下变成 $\binom {y+j}{j+1}$。可以直接用高精度硬算。时间复杂度是 $O(n \log^3 V)$，实际上带很小的常数所以能过。

丑陋的代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int bas=1e9;
struct bigint{
	vector<int> d;
	void set(int x){
		d.clear();
		if(x==0){
			d.push_back(0);
			return ;
		}
		while(x>0) d.push_back(x%bas),x/=bas;
	}
	bigint operator*(int b) const{
		bigint ans;
		ans.d.resize(d.size());
		__int128 cnt=0;
		for(size_t i=0;i<d.size();++i){
			__int128 nw=(__int128)d[i]*b+cnt;
			ans.d[i]=nw%bas,cnt=nw/bas;
		}
		while(cnt>0) ans.d.push_back(cnt%bas),cnt/=bas;
		return ans;
	}
	bigint operator/(int b) const{
		bigint ans;
		ans.d.resize(d.size());
		__int128 rem=0;
		for(int i=d.size()-1;i>=0;i--){
			__int128 nw=rem*bas+d[i];
			ans.d[i]=nw/b,rem=nw%b;
		}
		while(ans.d.size()>1 && ans.d.back()==0) ans.d.pop_back();
		return ans;
	}
	bigint operator-(const bigint& x) const{
		bigint ans;
		ans.d.resize(d.size());
		int cnt=0;
		for(int i=0;i<d.size();i++){
			int nw=d[i]-cnt;
			if(i<x.d.size()) nw-=x.d[i];
			if(nw<0) nw+=bas,cnt=1;
			else cnt=0;
			ans.d[i]=nw;
		}
		while(ans.d.size()>1 && ans.d.back()==0) ans.d.pop_back();
		return ans;
	}
	bool operator>=(const bigint& x) const{
		if(d.size()!=x.d.size()) return d.size()>x.d.size();
		for(int i=d.size()-1;i>=0;i--)
			if(d[i]!=x.d[i]) return d[i]>x.d[i];
		return 1;
	}
};
int n,A,B;
bool check(int x){
	bigint yn;
	yn.set(n);
	for(int j=0;j*B<=x;j++){
		int y=(x-j*B)/A;
		if(y==0) continue;
		bigint sum;
		sum.set(1);
		for(int k=1;k<=j+1;k++) sum=sum*(y+j-k+1);
		for(int k=1;k<=j+1;k++) sum=sum/k;
		if(sum>=yn) return 1;
		yn=yn-sum;
	}
	return 0;
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int t;cin>>t;
	while(t--){
		cin>>n>>A>>B;
		if(n==1){
			cout<<0<<endl;
			continue;
		}
		n--;
		int l=0,r=1e18;
		int ans=1e18;
		while(l<=r){
			int mid=(l+r)/2;
			if(check(mid)) ans=mid,r=mid-1;
			else l=mid+1;
		}
		cout<<ans<<endl;
	}
	return 0;
}
```
