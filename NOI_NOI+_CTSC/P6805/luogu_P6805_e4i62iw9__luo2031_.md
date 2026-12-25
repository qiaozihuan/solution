[传送门](https://www.luogu.com.cn/problem/P6805)  
## 大意
给出一个树形图 $T={V,E},|V|=n-1$，每次修改会向 $D$ 个节点上挂上叶子，求覆盖所有边且总长度最小的路径集 $P$ 使：  
$\bigcup_{(\text{path})T\in P}\{\text{begin}_T,\text{end}_T\}=\text{leaves}$  
且  
$\bigcap_{(\text{path})T\in P}\{\text{begin}_T,\text{end}_T\}=\varnothing$。
## 思路
考虑 $u$ 的子树 $g=\text{subtree}_u$ 和边 $e=(u,\text{fa}_u)$。  
当 $g$ 含有奇数个叶子，在子树内两两配对后留一个离开子树。贡献 $1$。  
当 $g$ 含有偶数个叶子，在子树内两两配对后留两个离开子树。贡献 $2$。  
但是现在不好维护。于是将贡献 $-1$，统计的时候加回来就好了。    
而加点等价于翻转该点到根的路径，显然树剖并线段树。  
注意一个点只需要翻转一次。  
时间复杂度 $O(n\log n+\log^2n\sum D)$。
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
//下面是AI写的快读
static char buf[1 << 16], *p1 = buf, *p2 = buf;
char gc(){
	return p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<16,stdin),p1==p2)?EOF:*p1++;
}
template<typename T>
inline void read(T&x) {
	x = 0; char c = gc();bool fccf= false;
	while (!isdigit(c)) fccf|= c == '-', c = gc();
	while (isdigit(c)) x = x * 10 + (c^ 48), c = gc();
	if (fccf) x = -x;
}
//线段树板子
template<typename node,typename tag,int siz>
class __common_sgt{
	node __b_val;tag __b_tag;//basic val&&basic tag
	function<node(node,node)>pu;//push up
	function<node(node,tag,int,int)>flu;//flush
	function<tag(tag,tag)>mt;//merge tag
	struct rnd{
		node dat;
		tag lt;
		rnd* ls;
		rnd* rs;
		rnd(node dt,tag tg):dat(dt),lt(tg),ls(nullptr),rs(nullptr){}
	};
	rnd* rt;
	void newnd(rnd*& p){
		p=(rnd*)calloc(1,sizeof(rnd));
		*p=rnd(__b_val,__b_tag);
	}
	void __basic_ins(int l,int r,rnd*& p,int L,int R,tag v){//内部函数：区间插入
		if(p==nullptr)newnd(p);
		if(l<=L&&r>=R){
			p->lt=mt(p->lt,v);
			p->dat=flu(p->dat,v,L,R);
			return ;
		}
		if(l>R||r<L)return ;
		if(L!=R)if(p->lt!=__b_tag){
			if(p->ls==nullptr)newnd(p->ls);
			p->ls->lt=mt(p->ls->lt,p->lt),
			p->ls->dat=flu(p->ls->dat,p->lt,L,(L+R)/2);
			if(p->rs==nullptr)newnd(p->rs);
			p->rs->lt=mt(p->rs->lt,p->lt),
			p->rs->dat=flu(p->rs->dat,p->lt,(L+R)/2+1,R);
		}
		p->lt=__b_tag;
		__basic_ins(l,r,p->ls,L,(L+R)/2,v);
		__basic_ins(l,r,p->rs,(L+R)/2+1,R,v);
		//特殊的更新答案方法，不会炸
		node nd=__b_val;bool fl=0;
		if(p->rs==nullptr&&!(p->ls==nullptr))nd=p->ls->dat
			,fl=1;
		if(p->ls==nullptr&&!(p->rs==nullptr))nd=p->rs->dat
			,fl=1;
		if(!(p->rs==nullptr)&&!(p->ls==nullptr))
			nd=pu(p->ls->dat,p->rs->dat),fl=1;
		if(fl)p->dat=nd;
	}
	node __basic_ask(int l,int r,rnd*& p,int L,int R){//内部函数：区间查询
		if(p==nullptr)newnd(p);
		if(L==R)
			return p->dat;
		else if(p->lt!=__b_tag){
			if(p->ls==nullptr)newnd(p->ls);
			p->ls->lt=mt(p->ls->lt,p->lt),
			p->ls->dat=flu(p->ls->dat,p->lt,L,(L+R)/2);
			if(p->rs==nullptr)newnd(p->rs);
			p->rs->lt=mt(p->rs->lt,p->lt),
			p->rs->dat=flu(p->rs->dat,p->lt,(L+R)/2+1,R);
		}
		p->lt=__b_tag;
		if(l<=L&&r>=R)
			return p->dat;
		//同理合并方式
		node nd=__b_val;bool fl=0;
		if(p->rs==nullptr&&!(p->ls==nullptr))nd=p->ls->dat
			,fl=1;
		if(p->ls==nullptr&&!(p->rs==nullptr))nd=p->rs->dat
			,fl=1;
		if(!(p->rs==nullptr)&&!(p->ls==nullptr))
			nd=pu(p->ls->dat,p->rs->dat),fl=1;
		if(fl)p->dat=nd;
		if(r<=(L+R)/2)
			return __basic_ask(l,r,p->ls,L,(L+R)/2);
		if(l>(L+R)/2)
			return __basic_ask(l,r,p->rs,(L+R)/2+1,R);
		return pu(__basic_ask(l,r,p->ls,L,(L+R)/2),
				  __basic_ask(l,r,p->rs,(L+R)/2+1,R));
	}
public:
	__common_sgt(function<node(node,node)>o_pu,
				 function<node(node,tag,int,int)>o_flu,
				 function<tag(tag,tag)>o_mt,node _bn,tag _bt):
	__b_val(_bn),__b_tag(_bt),
	pu(o_pu),flu(o_flu),mt(o_mt){newnd(rt);}
	void ins(int l,int r,tag val){__basic_ins(l,r,rt,1,siz,val);}//接口
	node ask(int l,int r){return __basic_ask(l,r,rt,1,siz);}//接口
};
__common_sgt<int,bool,100001>sgt{//定义一个线段树
	[](int a,int b){return a+b;},
	[](int a,bool b,int l,int r)
	{return b?(r-l+1-a):a;},
	[](bool a,bool b){return a^b;},
	0,0
};
int n,m,q,d,f[100001],s[100001],h[100001],t[100001],r,o[100001],a[100001],lf_sum,sn[100001];
bool voo[100001],foo[100001];
vector<int>e[100001];
//树剖，没啥好说的
void dfs1(int p){
	for(int t:e[p])if(t!=a[p]){
		a[t]=p;dfs1(t);s[p]+=s[t];
		if(s[t]>s[h[p]])h[p]=t;sn[p]++;
	}if(!s[p])s[p]=1;
}
void dfs2(int p,int top){
	t[p]=++m;o[p]=top;
	if(h[p])dfs2(h[p],top);
	for(int t:e[p]){
		if(t==a[p]||t==h[p])continue;
		dfs2(t,t);
	}
}
void rev(int k){
	while(k){
		sgt.ins(t[o[k]],t[k],1);
		k=a[o[k]];
	}
}
int main(){
	ios::sync_with_stdio(0);cout.tie(0);
	read(n);read(q);
	for(int i=1;i<n;i++){
		int u,v;read(u),read(v);
		//建图
		e[u].push_back(v);
		e[v].push_back(u);
	}
	for(int i=1;i<=n;i++)
		if(e[i].size()!=1)r=i;
	dfs1(r);dfs2(r,r);for(int i=1;i<=n;i++)
		if(s[i]%2==0)sgt.ins(t[i],t[i],1);
	lf_sum=s[r];
	while(q--){
		read(d);
		for(int i=1;i<=d;i++)read(f[i]);
		for(int i=1;i<=d;i++){//算叶子
			if(!sn[f[i]]){lf_sum--;voo[f[i]]^=1;}
			sn[f[i]]++;lf_sum++;voo[f[i]]^=1;
		}
		if(lf_sum%2){
			cout<<"-1\n";
			for(int i=1;i<=d;i++){
				sn[f[i]]--;lf_sum--;voo[f[i]]=0;
				if(!sn[f[i]]){lf_sum++;}
			}continue;
		}
		for(int i=1;i<=d;i++)if(voo[f[i]]&&!foo[f[i]]){rev(f[i]);foo[f[i]]=1;}//记！得！去！重！
		sgt.ins(1,1,sgt.ask(1,1));
		cout<<n+d-1+sgt.ask(1,n)<<endl;
		for(int i=1;i<=d;i++){if(voo[f[i]])rev(f[i]);voo[f[i]]=0;foo[f[i]]=0;}//还原
		for(int i=1;i<=d;i++){
			sn[f[i]]--;lf_sum--;
			if(!sn[f[i]]){lf_sum++;}
		}
	}
	return 0;//完结撒花
}
```
