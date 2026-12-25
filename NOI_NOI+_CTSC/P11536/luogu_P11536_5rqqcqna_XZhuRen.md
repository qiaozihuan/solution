首先容易想到扫描线。

询问对于当前点做左端点，有哪些点做右端点是合理合法的。

由于只有单点查询，所以每个标记都可以下传到底。

发现在右端点新加一条线段 $[l,r]$ 的结果为：

还可以取到版本在 $[l-1,r)$ 内所有版本答案在区间 $[1,l)$ 上的并。

反向思维：

维护每个点最后在哪个版本被取到。

则：维护 $\max$ 代表这个点当前可以完美覆盖的最右点 $R$（初始为 $i-1$）。

每次对 $[1,l)$ 部分，$R\le (l-1)$ 的 $R$ 全修改成 $i$。

由于不存在什么维护的信息，所以维护标记就行了。

这里维护 $\max$ 只是为了方便查询。

Code：


```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
//首先容易想到扫描线。
//询问对于当前点做左端点，有哪些点做右端点是合理合法的。
//由于只有单点查询，所以每个标记都可以下传到底。
//发现在右端点新加一条线段[l,r]的结果为：
//还可以取到版本在[l-1,r)内所有版本答案在区间[1,l)上的并。
//反向思维：
//维护每个点最后在哪个版本被取到
//则：
//维护max代表这个点当前可以完美覆盖的最右点R（初始为i-1）
//每次对(1-(l-1))部分，>=l-1的R全干成i
//由于不存在什么维护的信息，所以维护标记就行了
//这里维护max只是为了方便查询
#define mkp make_pair
struct Node{
	int l,r;
	int max;
	bool istg=0;
	pair<int,int>tag;
}t[N*4];
#define ls (o<<1)
#define rs (ls|1)
#define mid ((l+r)>>1)
void ontag(int o,pair<int,int>tg){
	if(t[o].max<tg.first){t[o].istg=0;return;}//打不了
	t[o].max=tg.second;t[o].tag=tg;t[o].istg=1;
}
void update(int o,pair<int,int>tg){
	if(!t[o].istg){ontag(o,tg);return;}//打标记
	if(tg.first<=t[o].tag.second)ontag(o,t[o].tag=mkp(min(tg.first,t[o].tag.first),tg.second));//合并标记
}
void pushdown(int o){
	if(!t[o].istg)return;
	update(ls,t[o].tag);
	update(rs,t[o].tag);
	t[o].istg=0;//删除这个sb标记
}
void pushup(int o){t[o].max=max(t[ls].max,t[rs].max);}
void build(int o,int l,int r){
	t[o]=(Node){l,r,(r-1),0};
	if(l==r)return;
	build(ls,l,mid),build(rs,mid+1,r);
}
void mdf(int o,int lt,int rt,pair<int,int>tg){
	int l=t[o].l,r=t[o].r;
	if(l>=lt&&r<=rt){update(o,tg);return;}
	pushdown(o);
	if(lt<=mid)mdf(ls,lt,rt,tg);
	if(rt>mid)mdf(rs,lt,rt,tg);
	pushup(o);
}
bool query(int o,int pos,int RT){
	int l=t[o].l,r=t[o].r;
	if(l==r)return t[o].max==RT;
	pushdown(o);
	return query(pos<=mid?ls:rs,pos,RT);
	pushup(o);
}
struct Seg{
	int l,r;
	int id;//id==0：加线段
};
vector<Seg>qs[N];
int n,m,q;
void init(){
	scanf("%d%d%d",&n,&m,&q);
	int l,r;
	for(int i=1;i<=m;i++){
		scanf("%d%d",&l,&r);
		qs[r].push_back((Seg){l,r,0});
	}
	for(int i=1;i<=q;i++){
		scanf("%d%d",&l,&r);
		qs[r].push_back((Seg){l,r,i});
	}
}
bool Ans[N];
void work(){
	build(1,1,n);
	for(int i=1;i<=n;i++){
		for(auto s:qs[i]){
			if(!s.id){
				mdf(1,1,s.l,mkp(s.l-1,i));
			}else{
				Ans[s.id]=query(1,s.l,i);
			}
		}
	}
	for(int i=1;i<=q;i++){
		Ans[i]?printf("YES\n"):printf("NO\n");
	}
}
int main(){
	init();
	work();
	return 0;
}
```
