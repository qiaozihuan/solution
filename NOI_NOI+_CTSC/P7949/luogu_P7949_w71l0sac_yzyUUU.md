# 题解：P7949 [✗✓OI R1] 左方之地

## 思路

令数列的第一项为 $0$，二进制显然是 $n$ 个零，然后两个数异或值为 $k$ 大概就是那两个数在二进制下有 $k$ 位不同。

然后每一个项只需要把前面的那一项的二进制随便挑选 $k$ 位反过来就可以了，这个可以深搜解决。

然后复杂度大概是 $O(2^n \times C_n^k)$，大概最坏是 $1048576 \times 184756 $ 约等于 $ 1.9 \times 10^{11}$ 的时间。

看似跑不过去，但是这个题数据水，发现 $n$ 选 $k$ 时如果 $k$ 比 $n-k$ 还要大的时候就不如直接选 $n-k$ 了。

然后注意一下循环顺序就可以了。

## 代码

```cpp
#include<bits/stdc++.h>
//#define int long long
using namespace std;
int n,k;
int p,q;
int v[1050006],a[21];
bool vis[1050006];
string an;
inline int num(string a) {
	int res=0,m=1;
	for(int i=a.size()-1; i>=0; i--) {
		if(a[i]=='1')res+=m;
		m*=2;
	}
	return res;
}
int f;
void dfs(int t,int s) {
	if(f)return;
	if(s==k) {
		string ss=an;
		for(int i=0; i<n; i++) {
//			cout<<a[i+1]<<" ";
			if(a[i+1]!=q) {
				ss[i]=(!(ss[i]-'0'))+'0';
			}
		}
//			cout<<"\n";
		int w=num(ss);
		if(vis[w]==0) {
			vis[w]=1;
			an=ss;
			f=1;
		}
		return;
	}
	if(q) {
		for(int i=t; i<=n; i++) {
			if(f)return;
			if(a[i]==1)continue;
			a[i]=1;
			dfs(t+1,s+1);
			a[i]=0;
		}
	} else {
		for(int i=n; i>=t; i--) {
			if(f)return;
			if(a[i]==1)continue;
			a[i]=1;
			dfs(t+1,s+1);
			a[i]=0;
		}
	}

}


signed main() {
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
//	cout<<(13^1);
	cin>>n>>k;
	if(n-k<k) {
		q=1;
		k=n-k;
	}
	p=(1<<n);
	for(int i=1; i<=n; i++)an+='0';
	vis[0]=1;
	v[1]=0;
	for(int i=2; i<=p; i++) {
		f=0;
		dfs(1,0);
		if(f==0) {
			cout<<0;
			return 0;
		}
		v[i]=num(an);
//		cout<<an<<" ";
	}
//	cout<"\n";
	cout<<1<<"\n";
	for(int i=1; i<=p; i++)cout<<v[i]<<" ";
}
//0000 0111 1001 1110
```

可能时间复杂度那里是我瞎说的。
