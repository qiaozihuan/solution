经典的三维偏序。  
考虑到其他做法要么码量大，要么思维难度大，所以我们选择二维树状数组。  
离散化一下，然后内层树状数组用哈希表实现动态开点。  
然后就是板子了。  
[AC Code](https://www.luogu.com.cn/record/258417554)：   
```
#include<bits/stdc++.h>
#include<bits/extc++.h>
using namespace std;
using namespace __gnu_pbds;
using namespace __gnu_cxx;
#define int long long
#define lowbit(x) ((x)&-(x))
const int M=2e9,N=3e5+5;
int n,q,x,y,z,ans[N],mx,my;
struct node{
	int a,b,c,t;
	bool operator<(const node&o)const{
		if(a!=o.a)return a>o.a;
		if(b!=o.b)return b>o.b;
		if(c!=o.c)return c>o.c;
		return t<o.t;
	}
};
vector<node>ops;
gp_hash_table<int,int>c[N];
void add(int x,int y,int v){
	for(int i=x;i<=mx;i+=lowbit(i))
		for(int j=y;j<=my;j+=lowbit(j))
			c[i][j]+=v;
}
int query(int x,int y){
	int res=0;
	for(int i=x;i>0;i-=lowbit(i)){
		for(int j=y;j>0;j-=lowbit(j)){
			auto k=c[i].find(j);
			if(k!=c[i].end())res+=k->second;
		}
	}
	return res;
}
int sum(int x1,int y1,int x2,int y2){
	return query(x2,y2)-query(x2,y1-1)-query(x1-1,y2)+query(x1-1,y1-1);
}
vector<int>lshx,lshy;
void lsh(){
	sort(lshx.begin(),lshx.end());
	auto edx=unique(lshx.begin(),lshx.end());
	sort(lshy.begin(),lshy.end());
	auto edy=unique(lshy.begin(),lshy.end());
	mx=edx-lshx.begin(),my=edy-lshy.begin();
	for(auto&op:ops){
		op.b=lower_bound(lshx.begin(),edx,op.b)-lshx.begin()+1;
		op.c=lower_bound(lshy.begin(),edy,op.c)-lshy.begin()+1;
	}
}
int32_t main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin >> n >> q;
	for(int i=1;i<=n;i++){
		cin >> x >> y;
		ops.push_back({x,y,x+y,0});
		lshx.push_back(y),lshy.push_back(x+y);
	}
	for(int i=1;i<=q;i++){
		cin >> x >> y >> z;
		ops.push_back({x,y,z,i});
		lshx.push_back(y),lshy.push_back(z);
	}
	sort(ops.begin(),ops.end());
	lsh();
	for(auto&op:ops){
		if(op.t)ans[op.t]=sum(op.b,op.c,mx,my);
		else add(op.b,op.c,1);
	}
	for(int i=1;i<=q;i++)cout << ans[i] << '\n';
}
```
