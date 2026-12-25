大家好，我非常喜欢暴力数据结构，所以我就用珂朵莉树过了这道题。  
**而且比大家的平衡树跑的都快。**  

---
众所周知，珂朵莉树的复杂度并不正确，只要没有区间赋值，复杂度就会水涨船高。  
所以我们选择让珂朵莉树维护原序列的映射。  
但这样仍旧是 $\mathcal{O}(n^2)$ 的。  
如果你是分块大师，你应该学过根号重构。  
不妨对珂朵莉树也这么做。  
当珂朵莉树中每有 $\mathcal{O}(\sqrt{n})$ 个段时，就将其重构。  
这样，其复杂度就（应该是，可能会假）来到了 $\mathcal{O}(n\sqrt{n})$。  
同时，其具有小到飞起的常数和逆天的线性空间。  
[4.44s 7.61MB AC Code：](https://www.luogu.com.cn/record/278692252)
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=3e5+5,B=1000,P=1e9+7;
int n,m,a[N],b[N],s[N],last;
struct node{
	int l,r,dlt,fil,rev;
	int size(){return r-l+1;}
	int sum(){
		if(fil!=-1)return (fil+dlt)*size();
		return s[r]-s[l-1]+dlt*size();
	}
};
vector<node>odt;
void rebuild(){
	if(odt.size()<B)
		return;
	int p=0;
	for(node&nd:odt)
		if(nd.fil!=-1){
			for(int i=1;i<=nd.size();i++)b[++p]=nd.fil+nd.dlt;
		}else {
			if(nd.rev)for(int i=nd.r;i>=nd.l;i--)b[++p]=a[i]+nd.dlt;
			else for(int i=nd.l;i<=nd.r;i++)b[++p]=a[i]+nd.dlt;
		}
	
	for(int i=1;i<=n;i++)a[i]=b[i],s[i]=s[i-1]+a[i];
	odt.clear(),odt.push_back({1,n,0,-1,0});
}
int split(int x){
	if(x==0)return 0;
	for(int i=0;i<odt.size();i++){
		if(odt[i].size()==x)return i+1;
		else if(odt[i].size()<x)x-=odt[i].size();
		else{
			if(odt[i].rev){
				odt.insert(odt.begin()+i+1,{odt[i].l,odt[i].r-x,odt[i].dlt,odt[i].fil,1});
				odt[i].l=odt[i].r-x+1;
			}else{
				odt.insert(odt.begin()+i+1,{odt[i].l+x,odt[i].r,odt[i].dlt,odt[i].fil,0});
				odt[i].r=odt[i].l+x-1;
			}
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
void assign(int l,int r,int v){
	int nl=split(l-1),nr=split(r);
	odt.erase(odt.begin()+nl,odt.begin()+nr);
	odt.insert(odt.begin()+nl,{l,r,0,v,0});
	rebuild();
}
void cpy(int l1,int r1,int l2,int r2){
	int nl2=split(l2-1),nr2=split(r2);
	vector<node>tmp(odt.begin()+nl2,odt.begin()+nr2);
	int nl1=split(l1-1),nr1=split(r1);
	odt.erase(odt.begin()+nl1,odt.begin()+nr1);
	odt.insert(odt.begin()+nl1,tmp.begin(),tmp.end());
	rebuild();
}
void swp(int l1,int r1,int l2,int r2){
	int nl1=split(l1-1),nr1=split(r1);
	vector<node>tmp1(odt.begin()+nl1,odt.begin()+nr1);
	int nl2=split(l2-1),nr2=split(r2);
	vector<node>tmp2(odt.begin()+nl2,odt.begin()+nr2);
	nl1=split(l1-1),nr1=split(r1);
	odt.erase(odt.begin()+nl1,odt.begin()+nr1);
	odt.insert(odt.begin()+nl1,tmp2.begin(),tmp2.end());
	nl2=split(l2-1),nr2=split(r2);
	odt.erase(odt.begin()+nl2,odt.begin()+nr2);
	odt.insert(odt.begin()+nl2,tmp1.begin(),tmp1.end());
	rebuild();
}
void rev(int l,int r){
	int nl=split(l-1),nr=split(r);
	vector<node>tmp(odt.begin()+nl,odt.begin()+nr);
	for(node&nd:tmp)nd.rev=!nd.rev;
	odt.erase(odt.begin()+nl,odt.begin()+nr);
	odt.insert(odt.begin()+nl,tmp.rbegin(),tmp.rend());
	rebuild();
}
int op,l,r,x,y;
int32_t main(){
	ios::sync_with_stdio(0),cin.tie(0);
	cin >> n >> m;
	for(int i=1;i<=n;i++)cin >> a[i],s[i]=s[i-1]+a[i];
	odt.push_back({1,n,0,-1,0});
	while(m--){
		cin >> op >> l >> r;
		l^=last,r^=last;
		if(op==1)cout << (last=sum(l,r)%P) << '\n';
		else if(op==2)cin >> x,x^=last,assign(l,r,x);
		else if(op==3)cin >> x,x^=last,add(l,r,x);
		else if(op==4)cin >> x >> y,x^=last,y^=last,cpy(x,y,l,r);
		else if(op==5)cin >> x >> y,x^=last,y^=last,swp(l,r,x,y);
		else rev(l,r);
	}
	for(node&nd:odt)
		if(nd.fil!=-1){
			for(int i=1;i<=nd.size();i++)cout << (nd.fil+nd.dlt)%P << ' ';
		}else {
			if(nd.rev)for(int i=nd.r;i>=nd.l;i--)cout << (a[i]+nd.dlt)%P << ' ';
			else for(int i=nd.l;i<=nd.r;i++)cout << (a[i]+nd.dlt)%P << ' ';
		}
}
```
