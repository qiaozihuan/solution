### 思路

首先曼哈顿距离是不好做的，考虑转切比雪夫距离。

我们先找到第 $k$ 小，考虑二分，对于每个点按 $x$ 排序后双指针满足 $x$ 的限制，对于 $y$ 的限制离散化后树状数组即可。

现在我们求出了第 $k$ 小，考虑把所有小于第 $k$ 小的拉出来，$\operatorname{set}$ 维护即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,k,b[250010],c[250010];struct Info{int x,y;}a[250010];
void add(int x,int y){for(;x<=n;x+=x&-x) c[x]+=y;}
int ask(int x){int ans=0;for(;x;x-=x&-x) ans+=c[x];return ans;}
signed main(){
	n=read();k=read();for(int i=1;i<=n;i++){int x=read(),y=read();a[i]={x+y,x-y};b[i]=x-y;}sort(a+1,a+1+n,[&](Info x,Info y){return x.x<y.x;});
	sort(b+1,b+1+n);int len=unique(b+1,b+1+n)-b-1;for(int i=1;i<=n;i++) a[i].y=lower_bound(b+1,b+1+len,a[i].y)-b;
	int l=0,r=4e9,mid,res=l;
	auto check=[&](int x){
		for(int i=1;i<=n;i++) c[i]=0;
		int res=0;for(int i=1,j=1;i<=n;i++){
			for(;j<i&&a[i].x-a[j].x>=x;j++) add(a[j].y,-1);
			int l=lower_bound(b+1,b+1+len,b[a[i].y]-x+1)-b,r=upper_bound(b+1,b+1+len,b[a[i].y]+x-1)-b-1;
			if(l<=r) res+=ask(r)-ask(l-1);add(a[i].y,1);
		}return res<k;
	};while(l<=r) check(mid=l+r>>1)?res=mid,l=mid+1:r=mid-1;
	vector<int>ans;set<array<int,2>>s;for(int i=1,j=1;i<=n;i++){
		for(;j<i&&a[i].x-a[j].x>=res;j++) s.erase({b[a[j].y],j});
		for(auto it=s.lower_bound({b[a[i].y]-res+1,0});it!=s.end();it++){
			if((*it)[0]-b[a[i].y]>=res) break;
			ans.push_back(max(a[i].x-a[(*it)[1]].x,abs((*it)[0]-b[a[i].y])));
		}s.insert({b[a[i].y],i});
	}sort(ans.begin(),ans.end());for(auto i:ans) cout<<i<<'\n';for(int i=1;i<=k-ans.size();i++) cout<<res<<'\n';
	return 0;
}
```
