为什么这场 BOI 出现了两个巨大难写的题/fn。

显然贪心策略就是每次找最左侧没有被覆盖的位置覆盖。

按 $x$ 扫描线，将平面转为进入区间和离开区间，维护若干个连续段，每个连续段有状态 $o=0/1$ 表示其在 $x\bmod 2=o$ 时开始被覆盖。

加入【进入区间】时操作为合并o相同的区间，加入【删除区间】时操作为删除若干个连续区间。

有三个无解条件，遇到这些条件需要停止扫描，分别是：
- $x$ 等于某值的区间全部加入完毕，存在长为奇数的区间。
- 删除区间时区间内存在两种不同的 $o$。
- 删除区间时与对应加入区间的距离为奇数。

额外维护最后满足区间 $o$ 全相等的位置 $nowX$，退出时答案就是 $nowX$。使用平衡树维护区间合并即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
struct point{
	int x,y;
}a[200005],tmp[400005];
int bx[200005],tot;
struct Event{
	int x,l,r,fl;
}e[200005];int etot;
void add(int x,int l,int r,int fl){
	e[++etot]={x,l,r,fl};
}
int nowX;
mt19937 rnd(119121120);
	struct Range{
		int l,r,o,x;
		bool operator <(const Range &b) const{
			return l<b.l;
		}
		bool operator <=(const Range &b) const{
			return l<=b.l;
		}
		bool operator ==(const Range &b) const{
			return l==b.l&&r==b.r&&o==b.o;
		}
	};
	struct node{
		int ls,rs,priority,sz;
		int cnt0,cnt1,cntodd;
		Range v;
	}t[1000005];int Ttot,root;
	int create(Range x){
		++Ttot;
		t[Ttot].ls=t[Ttot].rs=0;
		t[Ttot].priority=rnd();
		t[Ttot].sz=1;
		t[Ttot].v=x;
		t[Ttot].cnt0=(x.o==0);
		t[Ttot].cnt1=(x.o==1);
		t[Ttot].cntodd=(x.l%2!=x.r%2);
		return Ttot;
	}
	#define lc t[rt].ls
	#define rc t[rt].rs
	int create(int l,int r,int o,int x){
		return create({l,r,o,x});
	}
	void pushup(int p){
		t[p].sz=t[t[p].ls].sz+t[t[p].rs].sz+1;
		t[p].cnt0=t[t[p].ls].cnt0+t[t[p].rs].cnt0+(t[p].v.o==0);
		t[p].cnt1=t[t[p].ls].cnt1+t[t[p].rs].cnt1+(t[p].v.o==1);
		t[p].cntodd=t[t[p].ls].cntodd+t[t[p].rs].cntodd+(t[p].v.r-t[p].v.l)%2;
	}
	void split(int rt,Range key,int &a,int &b){
		if(!rt){
			a=b=0;
			return;
		}
		if(t[rt].v<=key){
			a=rt;
			split(rc,key,rc,b);
		}else{
			b=rt;
			split(lc,key,a,lc);
		}
		pushup(rt);
	}
	void splitsz(int rt,int sz,int &a,int &b){
		if(!rt){
			a=b=0;
			return;
		}
		if(t[lc].sz<sz){
			a=rt;
			splitsz(rc,sz-t[lc].sz-1,rc,b);
		}else{
			b=rt;
			splitsz(lc,sz,a,lc);
		}
		pushup(rt);
	}
	int merge(int a,int b){
		if(!a) return b;
		if(!b) return a;
		if(t[a].priority<t[b].priority){
			t[b].ls=merge(a,t[b].ls);
			pushup(b);
			return b;
		}else{
			t[a].rs=merge(t[a].rs,b);
			pushup(a);
			return a;
		}
	}
void exitproc(int x){
	cout<<x<<"\n";
	exit(0);
}
void addrg(int l,int r,int x){
	Range tmp={l,r,x%2,x};
	int L=0,R=0;
	split(root,tmp,L,R);
	int Lt=0,Rt=0;
	if(t[L].sz){
		splitsz(L,t[L].sz-1,L,Lt);
		if(Lt&&tmp.o==t[Lt].v.o&&tmp.l==t[Lt].v.r){
			tmp.l=t[Lt].v.l;
			Lt=0;
		}
	}
	if(t[R].sz){
		splitsz(R,1,Rt,R);
		if(Rt&&tmp.o==t[Rt].v.o&&tmp.r==t[Rt].v.l){
			tmp.r=t[Rt].v.r;
			Rt=0;
		}
	}
	root=merge(merge(merge(L,Lt),create(tmp)),merge(Rt,R));
}
void delrg(int l,int r,int x){
	Range tmp={l,r,x%2,x},tmpl={l-1,l-1,0,0},tmpr={r-1,r-1,0,0};
	int L=0,M=0,R=0,Lt=0;
	split(root,tmpr,M,R);
	split(M,tmpl,L,M);
	if(t[L].sz){
		splitsz(L,t[L].sz-1,L,Lt);
		if(t[Lt].v.r>l){
			M=merge(Lt,M);
		}else{
			L=merge(L,Lt);
		}
	}
	if(t[M].sz>1){
		exitproc(nowX);
	}
	int lM=0,rM=0;
	if(t[M].v.o!=tmp.o){
		if(nowX==t[M].v.x) exitproc(tmp.x-1);
		exitproc(nowX);
	}
	if(M&&t[M].v.l<l) lM=create(t[M].v.l,l,t[M].v.o,t[M].v.x);
	if(M&&t[M].v.r>r) rM=create(r,t[M].v.r,t[M].v.o,t[M].v.x);
	root=merge(merge(L,lM),merge(rM,R));
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>tmp[i].x>>tmp[i].y;
		tmp[i+n]=tmp[i];
	}
	for(int i=1;i<=n;i++) if(tmp[i].x==0){
		for(int j=i;j<=i+n-1;j++){
			a[j-i+1]=tmp[j];
		}
		if(a[2].x!=0) reverse(a+2,a+n+1);
		break;
	}
	for(int i=1;i<n;i++){
		if(a[i+1].x==a[i].x){
			if((a[i+1].y>a[i].y)==(a[2].y>a[1].y)){
				add(a[i].x,min(a[i].y,a[i+1].y),max(a[i].y,a[i+1].y),1);
			}else{
				add(a[i].x,min(a[i].y,a[i+1].y),max(a[i].y,a[i+1].y),-1);
			} 
		}
	}
	sort(e+1,e+1+etot,[&](Event x,Event y){
		if(x.x==y.x) return x.fl>y.fl;
		return x.x<y.x;
	});
	for(int i=1;i<=etot;i++){
		int l=e[i].l,r=e[i].r;
		if(e[i].fl==1) addrg(l,r,e[i].x);
		else delrg(l,r,e[i].x);
		if(e[i].x!=e[i+1].x||i==etot){
			if(t[root].cntodd){
				break;
			}
			if(t[root].cnt0==0){
				if(i==etot) nowX=e[i].x;
				else nowX=e[i+1].x-(e[i+1].x%2!=1);
			}
			if(t[root].cnt1==0){
				if(i==etot) nowX=e[i].x;
				else nowX=e[i+1].x-(e[i+1].x%2!=0);
			}
		}
	}
	exitproc(nowX);
}
```
