大家好，我非常喜欢暴力数据结构，所以我就用分块过了这道题。  
而且在**基本没有卡常的情况下**比所有平衡树（包括前最优解的 WBLT）跑的快。

---
众所周知，珂朵莉树是一种非常简单的暴力数据结构，但是在构造数据下会被卡成 $\mathcal{O}(n^2)$ 的暴力。  
但我们不妨借鉴其思想，将原序列设为整段，修改后的部分序列设为散段。  
当大量 `split` 时，段数会暴涨，所以我们每次出现 $\mathcal{O}(\sqrt{n})$ 段时就重构一次。  
剩下的非常简单：  
- 区间加：`split` 出两个端点，对其中的段打懒标记。
- 区间和：`split` 出两个端点，用前缀和处理静态区间和，再加上懒标记。
- 区间复制：`split` 出四个端点，暴力复制段。

代码相当短。  
[AC Code](https://www.luogu.com.cn/record/278338264)：  
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+5,B=600;
int a[N],b[N],s[N],n,m;

struct node{
	int l,r,dlt;
	int size(){return r-l+1;}
	int sum(){return s[r]-s[l-1]+dlt*size();}
};
vector<node>odt;
void rebuild(){
	if(odt.size()<B)return;
	int p=0;
	for(node&nd:odt)for(int i=nd.l;i<=nd.r;i++)b[++p]=a[i]+nd.dlt;
	for(int i=1;i<=n;i++)a[i]=b[i],s[i]=s[i-1]+a[i];
	odt.clear();
	odt.push_back({1,n,0});
}
int split(int x){
	if(x==0)return 0;
	for(int i=0;i<odt.size();i++){
		if(odt[i].size()==x)return i+1;
		else if(odt[i].size()<x)x-=odt[i].size();
		else{
			odt.insert(odt.begin()+i+1,{odt[i].l+x,odt[i].r,odt[i].dlt});
			odt[i].r=odt[i].l+x-1;
			return i+1;
		}
	}
	return odt.size();
}
void add(int l,int r,int v){
	int nl=split(l-1),nr=split(r);
	for(int i=nl;i<nr;i++)odt[i].dlt+=v;
	rebuild();
}
int sum(int l,int r){
	int nl=split(l-1),nr=split(r),ans=0;
	for(int i=nl;i<nr;i++)ans+=odt[i].sum();
	rebuild();
	return ans;
}
void mov(int l1,int r1,int l2,int r2){
	int nl2=split(l2-1),nr2=split(r2);
	vector<node>tmp(odt.begin()+nl2,odt.begin()+nr2);
	int nl1=split(l1-1),nr1=split(r1);
	odt.erase(odt.begin()+nl1,odt.begin()+nr1);
	odt.insert(odt.begin()+nl1,tmp.begin(),tmp.end());
	rebuild();
}
int op,c,d,e,f;
int32_t main(){
	ios::sync_with_stdio(0),cin.tie(0);
	cin >> n >> n >> m;
	for(int i=1;i<=n;i++)cin >> a[i],s[i]=s[i-1]+a[i];
	odt.push_back({1,n,0});
	while(m--){
		cin >> op >> c >> d;
		if(op==1)cin >> e,add(c,d,e);
		else if(op==2)cin >> e >> f,mov(c,d,e,f);
		else cout << sum(c,d) << '\n';
	}
}
```
