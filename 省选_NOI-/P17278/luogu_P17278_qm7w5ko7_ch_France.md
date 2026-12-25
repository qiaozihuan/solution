[点击此处食用更佳。](https://www.luogu.com.cn/article/qm7w5ko7)

## 思路：

从条件 $|x_i|=|x_{i-1}+1|$ 可得：
$$x_i=\pm (x_{i-1}+1)$$
令 $z_i=2x_i+1$。则 $z_i$ 为奇数，且 $z_0=1$。

递推关系变为：

- 当 $x_i=x_{i-1}+1$ 时：$z_i=z_{i-1}+2$。
- 当 $x_i=-x_{i-1}-1$ 时：$z_i=-z_{i-1}$。

对于好序列，我们有一个恒等式：
$$\sum\limits_{i=0}^{n} x_i=\frac{x_n^2x_n-n}{2}$$
证明如下：

因为
$$x_i^2=(x_{i-1}+1)^2=x_{i-1}^2+2x_{i-1}+1$$
所以
$$x_{i-1}=\frac{x_i^2-x{i-1}^2-1}{2}$$
所以：
$$\sum\limits_{i=1}^{n} x_{i-1}=\sum\limits_{i=1}^{n} \frac{x_i^2-x_{i-1}^2-1}{2}=\frac{x_n^2-x_0^2-1}{2}=\frac{x_n^2-1}{2}$$
而
$$\sum\limits_{i=1}^{n} x_{i-1}=x_0+x_1+x_2+ \cdots +x_{n-1}=\sum\limits{i=0}……{n-1} x_i$$
所以
$$\sum\limits{i=0}^{n-1} x_i=\frac{x_n^2-n}{2}$$
因此
$$\sum\limits_{i=0}^{n} x_i=\sum\limits_{i=0}^{n-1} x_i+x_n=\frac{x_n^2+2x_n-n}{2}$$
接下来我们用 $z_n$ 表示求和：

已知：$x_n=\frac{z_n-1}{2}$，代入得：
$$\sum\limits_{i=0}^{n} x_i=\frac{z_n^2+2z_n-4n-3}{8}$$
所以不和谐值为：
$$s(x)=|\frac{z_n^2+2z_n-4n-3}{8}|$$
由于 $z_i$ 为奇数，${z_n^2+2z_n-4n-3}$ 这个式子为 $8$ 的倍数，为了最小化 $s(x)$，我们只需要让 $z_n$ 尽可能的接近某个值。

令 $K=4n+4$，则：

$$a_n^2+2z_n-4n-3=(z_n+1)^2-2(n+1)$$
所以：
$$\sum\limits_{i=0}^{n} x_i=\frac{(z_n+1)^2-2(n+1)}{8}$$
因此：
$$s(x)=\frac{|(z_n+1)^2-2(n+1)|}{8}$$
证毕。

## Code:
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
bool check(int x,int y,int d){
	if(abs(y-x)>d) return false;
	return ((y-x-d)%2==0);
}
int t,n,m;
signed main(){
	cin>>t;
	while(t--){
		cin>>n>>m;
		map<int,vector<int> > a;
		for(int i=0;i<m;i++){
			int w,c;
			cin>>w>>c;
			a[w].push_back(c);
		}
		bool f=0;
		vector<pair<int,int> > b;
		for(auto it:a){
			auto v=it.second;
			int c=v[0];
			for(auto cc:v){
				if(cc!=c){
					f=1;
					break;
				}
			}
			if(f) break;
			b.push_back({it.first,c});
		}
		if(f){
			cout<<"-1"<<endl;
			continue;
		}
		sort(b.begin(),b.end());
		int cur=0;
		set<int> s;
		s.insert(1);
		for(auto it:b){
			int w=it.first;
			int c=it.second;
			int d=(w-1)-cur;
			if(d<0){
				f=1;
				break;
			}
			bool fc=0,fn=0;
			for(auto x:s){
				if(check(x,c,d)) fc=1;
				if(check(x,-c,d)) fn=1;
			}
			if(!fc&&!fn){
				f=1;
				break;
			}
			set<int> ns;
			if(fc) ns.insert(c+1);
			if(fn) ns.insert(-c-1);
			s=ns;
			cur=w;
		}
		if(f){
			cout<<"-1"<<endl;
			continue;
		}
		int d=n-cur;
		int k=n+1;
		int good=0x3f3f3f3f3f3f3f3f;
		for(auto x:s){
			int l=x-d;
			int r=x+d;
			int p=(x+d)&1;
			int ks=sqrt(k);
			for(int i=-5;i<=5;i++){
				int y=ks+i;
				if(y<l||y>r) continue;
				if((y&1)!=p) continue;
				good=min(good,abs(y*y-k));
			}
			for(auto y:{l,r}){
				if((y&1)!=p) y+=(y<0?-1:1);
				if(y>=l&&y<=r&&((y&1)==p)) good=min(good,abs(y*y-k));
			}
		}
		if(good==0x3f3f3f3f3f3f3f3f) cout<<"-1"<<endl;
		else cout<<good/2<<endl;
	}
	return 0;
}
```
