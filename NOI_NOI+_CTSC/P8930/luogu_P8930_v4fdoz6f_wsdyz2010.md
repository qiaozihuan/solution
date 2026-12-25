### 前言
此篇题解在讨论区收到了@MyShiroko在[讨论区](https://www.luogu.com.cn/discuss/1176987)里的思路启发。

---


### 题目描述
你需要维护一个数据结构支持以下操作：

1. 对 $a_i$ 进行单点修改。 
2. 给定 $l$、$r$、$p$、$q$，将序列 $a$ 中下标在 $l$ 到 $r$ 中，值域在 $p$，$q$ 之中的数取出，称为序列 $p$。每次可在序列中找两个相同的值，并进行**抵消**操作。操作后，这两个数会消失。当一个原本存在在序列 $p$ 中的数彻底消失之后，每个小于这两个数的数出现次数都会 $-1$。要求这个序列中的最小值最大。求出这个最大的最小值。

---

### 题意转化
首先，我们将所有出现次数 $>2$ 的数都抵消到只剩 $1$ 或 $2$ 个。我们可以发现，若有一个数彻底抵消，那么所有比它小的，出现次数为 $1$ 的数都会消失。我们考虑找到最小的出现次数为偶数的数，并让它抵消掉。因为：

- 出现次数为 $2$ 的数不可能因为比他大的数消失而消失。
- 对于最小的出现次数为偶数的数，答案是它的后继。而对于更大的书，答案就是这个偶数。

综上所述，题意即为找到最小的出现次数为偶数的数。

---
### 思路

看到这题没有强制在线，同时观察数据范围，考虑使用带修莫队。但是直接暴力统计会导致超时，我们考虑额外使用至于分块来维护块内信息。

---

### code
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,a[100005],l[405],r[405],p[100005],size,cnt1,cnt2,t,t2,tot[100005],cnta[405],cntb[405],out[100005],d[100005];
struct data{
	int l,r,p,q,time,id;
}q[100005];
bool operator < (const data a,const data b){
	if(a.l/size==b.l/size){
		if(a.r/size==b.r/size){
			return a.time<b.time;
		}
		return a.r/size<b.r/size;
	}
	return a.l/size<b.l/size;
}
struct node{
	int las,nxt,num;
}c[100005];
inline int read(){
	int x=0,f=1;
	char ch=getchar();
	while(ch<48||ch>57){
		if(ch=='-')f=-1;
		ch=getchar();
	}
	while(ch>=48&&ch<=57){
		x=(x<<3)+(x<<1)+(ch^48);
		ch=getchar();
	}
	return x*f;
}
inline int query(const int x,const int y){
	bool f=false;
	if(p[x]==p[y]){
		for(int i=x;i<=y;++i){
			if(f&&tot[i])return i;
			if((tot[i]&1)==0&&tot[i]!=0){
				f=true;
			}
		}
	}
	else{
		for(int i=x;i<=r[p[x]];++i){
			if(f&&tot[i])return i;
			if((tot[i]&1)==0&&tot[i]!=0){
				f=true;
			}
		}
		for(int i=p[x]+1;i<=p[y]-1;++i){
			if(cnta[i]&&!f||cntb[i]&&f){
				for(int j=l[i];j<=r[i];++j){
					if(f&&tot[j])return j;
					if((tot[j]&1)==0&&tot[j]!=0){
						f=true;
					}
				}
			}
		}
		for(int i=l[p[y]];i<=y;++i){
			if(f&&tot[i])return i;
			if((tot[i]&1)==0&&tot[i]!=0){
				f=true;
			}
		}
	}
	return -1;
}
inline void modui(const int x,const int y,const int lt){
	for(int i=q[x].l;i<=q[x].r;++i){
		tot[a[i]]++;
		cntb[p[a[i]]]++;
		if((tot[a[i]]&1)==0)cnta[p[a[i]]]++;
		if((tot[a[i]]&1)==1&&tot[a[i]]>1)cnta[p[a[i]]]--;
	}
	if(lt<q[x].time){
		for(int i=lt+1;i<=q[x].time;++i){
			a[c[i].num]=c[i].nxt;
			if(q[x].l<=c[i].num&&c[i].num<=q[x].r&&c[i].las!=c[i].nxt){
				tot[c[i].las]--;
				tot[c[i].nxt]++;
				cntb[p[c[i].las]]--;
				cntb[p[c[i].nxt]]++;
				if((tot[c[i].las]&1)==1)cnta[p[c[i].las]]--;
				if((tot[c[i].las]&1)==0&&tot[c[i].las])cnta[p[c[i].las]]++;
				if((tot[c[i].nxt]&1)==1&&tot[c[i].nxt]>1)cnta[p[c[i].nxt]]--;
				if((tot[c[i].nxt]&1)==0)cnta[p[c[i].nxt]]++;
			}
		}
	}
	if(lt>q[x].time){
		for(int i=lt;i>=q[x].time+1;--i){
			a[c[i].num]=c[i].las;
			if(q[x].l<=c[i].num&&c[i].num<=q[x].r&&c[i].las!=c[i].nxt){
				tot[c[i].nxt]--;
				tot[c[i].las]++;
				cntb[p[c[i].nxt]]--;
				cntb[p[c[i].las]]++;
				if((tot[c[i].nxt]&1)==1)cnta[p[c[i].nxt]]--;
				if((tot[c[i].nxt]&1)==0&&tot[c[i].nxt])cnta[p[c[i].nxt]]++;
				if((tot[c[i].las]&1)==1&&tot[c[i].las]>1)cnta[p[c[i].las]]--;
				if((tot[c[i].las]&1)==0)cnta[p[c[i].las]]++;
			}
		}
	}
	out[q[x].id]=query(q[x].p,q[x].q);
	for(int i=x+1;i<=y;++i){
		if(q[i].time<q[i-1].time){
			for(int j=q[i-1].time;j>=q[i].time+1;--j){
				a[c[j].num]=c[j].las;
				if(q[i-1].l<=c[j].num&&c[j].num<=q[i-1].r&&c[j].las!=c[j].nxt){
					tot[c[j].nxt]--;
					tot[c[j].las]++;
					cntb[p[c[j].nxt]]--;
					cntb[p[c[j].las]]++;
					if((tot[c[j].nxt]&1)==1)cnta[p[c[j].nxt]]--;
					if((tot[c[j].nxt]&1)==0&&tot[c[j].nxt])cnta[p[c[j].nxt]]++;
					if((tot[c[j].las]&1)==1&&tot[c[j].las]>1)cnta[p[c[j].las]]--;
					if((tot[c[j].las]&1)==0)cnta[p[c[j].las]]++;
				}
			}
		}
		if(q[i].time>q[i-1].time){
			for(int j=q[i-1].time+1;j<=q[i].time;++j){
				a[c[j].num]=c[j].nxt;
				if(q[i-1].l<=c[j].num&&c[j].num<=q[i-1].r&&c[j].las!=c[j].nxt){
					tot[c[j].las]--;
					tot[c[j].nxt]++;
					cntb[p[c[j].las]]--;
					cntb[p[c[j].nxt]]++;
					if((tot[c[j].las]&1)==1)cnta[p[c[j].las]]--;
					if((tot[c[j].las]&1)==0&&tot[c[j].las])cnta[p[c[j].las]]++;
					if((tot[c[j].nxt]&1)==1&&tot[c[j].nxt]>1)cnta[p[c[j].nxt]]--;
					if((tot[c[j].nxt]&1)==0)cnta[p[c[j].nxt]]++;
				}
			}
		}
		if(q[i].l<q[i-1].l){
			for(int j=q[i-1].l-1;j>=q[i].l;--j){
				tot[a[j]]++;
				cntb[p[a[j]]]++;
				if((tot[a[j]]&1)==1&&tot[a[j]]>1)cnta[p[a[j]]]--;
				if((tot[a[j]]&1)==0)cnta[p[a[j]]]++;
			}
		}
		if(q[i].l>q[i-1].l){
			for(int j=q[i].l-1;j>=q[i-1].l;--j){
				tot[a[j]]--;
				cntb[p[a[j]]]--;
				if((tot[a[j]]&1)==1)cnta[p[a[j]]]--;
				if((tot[a[j]]&1)==0&&tot[a[j]])cnta[p[a[j]]]++;
			}
		}
		if(q[i].r<q[i-1].r){
			for(int j=q[i].r+1;j<=q[i-1].r;++j){
				tot[a[j]]--;
				cntb[p[a[j]]]--;
				if((tot[a[j]]&1)==1)cnta[p[a[j]]]--;
				if((tot[a[j]]&1)==0&&tot[a[j]])cnta[p[a[j]]]++;
			}
		}
		if(q[i].r>q[i-1].r){
			for(int j=q[i-1].r+1;j<=q[i].r;++j){
				tot[a[j]]++;
				cntb[p[a[j]]]++;
				if((tot[a[j]]&1)==1&&tot[a[j]]>1)cnta[p[a[j]]]--;
				if((tot[a[j]]&1)==0)cnta[p[a[j]]]++;
			}
		}
		out[q[i].id]=query(q[i].p,q[i].q);
	}
}
signed main(){
	n=read(),m=read();
	for(int i=1;i<=n;++i)d[i]=a[i]=read();
	t=sqrt(n);
	t2=pow(n,0.3333333);
	size=n/t2;
	for(int i=1;i<=t;++i){
		l[i]=(i-1)*t+1;
		r[i]=i*t;
	}
	if(r[t]!=n){
		t++;
		l[t]=r[t-1]+1;
		r[t]=n;
	}
	for(int i=1;i<=t;++i){
		for(int j=l[i];j<=r[i];++j){
			p[j]=i;
		}
	}
	for(int i=1;i<=m;++i){
		int op=read();
		if(op==1){
			++cnt1;
			c[cnt1].num=read();
			c[cnt1].nxt=read()+d[c[cnt1].num];
			c[cnt1].las=d[c[cnt1].num];
			d[c[cnt1].num]=c[cnt1].nxt;
		}
		else{
			++cnt2;
			q[cnt2].l=read();
			q[cnt2].r=read();
			q[cnt2].p=read();
			q[cnt2].q=read();
			q[cnt2].id=cnt2;
			q[cnt2].time=cnt1;
		}
	}
	sort(q+1,q+cnt2+1);
	modui(1,cnt2,0);
	for(int i=1;i<=cnt2;++i)cout<<out[i]<<'\n';
	return 0;
}
/*
P8930 神,不惧死亡 
题目描述:
支持单点修改以及一个询问操作 
询问操作: 给定l,r,p,q
在[l,r]区间内,寻找值域在[p,q]之间的数,成为一个数列 
每次他在数列中可以选中两个相同的值,并抵消他们 
抵消操作后,这两个数会消失 
当有一个数值彻底消失的时候,每个小于这两个数的数的出现次数都会-1
要求剩余数列中的最小值最大 
求这个最大的最小值 
Time Limits: 2.00s
Memory Limits: 128.00MB 
1<=n,m<=100000

最优策略:
将序列中的数从小到大排序 
考虑从最小值开始,将每个出现次数为奇数的数出现次数减到1
因为如果有一个数的出现次数大于1,那么无法通过让比他大的数消失从而消除掉它 
而对于出现次数为偶数的数,考虑将它的出现次数抵消为0 
这样是最优策略 
整理,即将题意转化为寻找数列中最小的出现次数为偶数的数

观察数据范围,时限,考虑带修莫队加值域分块  
*/
```

---

### Tips

- 模运算较慢，可使用位运算卡常。
- 建议在莫队内用变量将一些数据定义下来，防止有时候手残打错。
