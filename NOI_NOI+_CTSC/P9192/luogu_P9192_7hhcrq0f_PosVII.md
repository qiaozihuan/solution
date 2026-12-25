**前言**

------------

这是一个码了 $10k$ 但是被小码量矩阵乘法动态 dp $O(V^3 n \log n)$ 吊打的彩笔。

考试时只给了一秒，动态 dp 凭什么能过啊！！！

这里是线段树 $O(V n \log n)$ 做法。

**思路**

------------

先考虑直接算一个区间的贡献，很显然可以贪心地来看，从左到右能匹配就匹配，能匹配多少就是多少。

我们先假装矩阵乘法动态 dp 是过不了的。

先想想没有修改的做法。

考虑分治，每次将 $[l,r]$ 的问题划分为 $[l,mid]$ 和 $[mid+1,r]$ 的子问题，然后再考虑两个区间合并时候的贡献。直接合并是 $O(n)$ 的，显然过不了。

考虑一下合并的过程，我们考虑把左区间的每一个后缀与右区间的每一个前缀结合，并求出这个区间的贡献。

有个很显然的贪心策略：左右两区间贪心地计算，左区间从左往右取，而右区间从右往左取，如果它们分别剩下的不完整的串能互相拼成一个完整的串就能多贡献一些。否则它们的贡献就是各自本身的贡献。

发现这些信息都是可以维护的，于是放在线段树上处理。

对于每个结点，记录以下信息：该区间本身的答案，该区间前缀/后缀的答案，该区间前缀/后缀能拼到的字符串位置，该区间如果已有一部分字符串被拼过时候能拼到的字符串位置，该区间如果已有一部分字符串被拼过时候的贡献。

有了这些信息，答案就很好求了。

**code**

------------

```
#include<bits/stdc++.h>
using namespace std;
#define int long long
template<typename G> inline void read(G &x) {x=0;G f=1;char ch=getchar();while((ch<'0'||ch>'9')&&ch!='-') ch=getchar();if(ch=='-') f=-1,ch=getchar();while(ch>='0'&&ch<='9') {x=x*10+(ch^48);ch=getchar();}x*=f;}
const int MAXN=2e5+5;
char str[MAXN];
int sub[6]={0,1,2,2,3,1};
struct Segment_Tree {
	struct node {
		int l,r;
		int ls[8],rs[8],lv[8],rv[8],ln[8],rn[8];
		int lval,rval,ans;
		node() {
			for(int i=0;i<=7;++i) ln[i]=rn[i]=ls[i]=rs[i]=lv[i]=rv[i]=0;
			lval=rval=ans=0;
		}
		node(int x,int y) {
			l=x,r=y;
			for(int i=0;i<=7;++i) ln[i]=rn[i]=ls[i]=rs[i]=lv[i]=rv[i]=0;
			lval=rval=ans=0;
		}
		friend node operator+(node x,node y) {
			node z(x.l,y.r);
			z.ans=x.ans+y.ans+x.rval*(y.r-y.l+1)+y.lval*(x.r-x.l+1);
			z.rval=y.rval+x.rval,z.lval=x.lval+y.lval;
			int sum=0;
			for(int i=1;i<=5;++i) {
				sum+=y.ln[i+1];
				z.ans+=x.rn[i]*sum;
			}
			for(int i=0;i<=5;++i) {
				z.rn[y.ls[i]]+=x.rn[i];
				z.rn[i]+=y.rn[i];
				z.rval+=y.lv[i]*x.rn[i];
				z.lv[i]=x.lv[i]+y.lv[x.ls[i]];
				z.ls[i]=y.ls[x.ls[i]];
			}
			for(int i=2;i<=7;++i) {
				z.ln[x.rs[i]]+=y.ln[i];
				z.ln[i]+=x.ln[i];
				z.lval+=x.rv[i]*y.ln[i];
				z.rv[i]=y.rv[i]+x.rv[y.rs[i]];
				z.rs[i]=x.rs[y.rs[i]];
			}
			return z;
		}
	}d[MAXN<<2];
	void build(int l,int r,int p) {
		d[p]=node(l,r);
		if(l==r) {
			if(str[l]=='b') {
				d[p].ln[7]=d[p].rn[1]=1;
				for(int i=0;i<=5;++i) {
					if(i==0) d[p].ls[i]=1;
					else d[p].ls[i]=i;
				}
				for(int i=2;i<=7;++i) {
					if(i==2) {
						d[p].rs[i]=7;
						d[p].rv[i]=1;
					}
					else d[p].rs[i]=i;
				}
			}
			else if(str[l]=='e') {
				d[p].ln[6]=d[p].rn[0]=1;
				for(int i=0;i<=5;++i) {
					if(i==1) d[p].ls[i]=2;
					else if(i==5) {
						d[p].ls[i]=0;
						d[p].lv[i]=1;
					}
					else d[p].ls[i]=i;
				}
				for(int i=2;i<=7;++i) {
					if(i==7) d[p].rs[i]=6;
					else if(i==3) d[p].rs[i]=2;
					else d[p].rs[i]=i;
				}
			}
			else if(str[l]=='s') {
				d[p].ln[7]=d[p].rn[0]=1;
				for(int i=0;i<=5;++i) {
					if(i==2) d[p].ls[i]=3;
					else if(i==3) d[p].ls[i]=4;
					else d[p].ls[i]=i;
				}
				for(int i=2;i<=7;++i) {
					if(i==5) d[p].rs[i]=4;
					else if(i==4) d[p].rs[i]=3;
					else d[p].rs[i]=i;
				}
			}
			else if(str[l]=='i') {
				d[p].ln[7]=d[p].rn[0]=1;
				for(int i=0;i<=5;++i) {
					if(i==4) d[p].ls[i]=5;
					else d[p].ls[i]=i;
				}
				for(int i=2;i<=7;++i) {
					if(i==6) d[p].rs[i]=5;
					else d[p].rs[i]=i;
				}
			}
			else {
				d[p].ln[7]=d[p].rn[0]=1;
				for(int i=0;i<=5;++i) d[p].ls[i]=i;
				for(int i=2;i<=7;++i) d[p].rs[i]=i;
			}
//			cout<<l<<' '<<r<<" "<<str[l]<<"!!!!\n";
//			cout<<d[p].rn[0]<<' '<<d[p].rn[1]<<" "<<d[p].rn[2]<<" "<<d[p].rn[3]<<" "<<d[p].rn[4]<<" "<<d[p].rn[5]<<endl;
			return;
		}
		int mid=(l+r)>>1;
		build(l,mid,p<<1);
		build(mid+1,r,p<<1|1);
		d[p]=d[p<<1]+d[p<<1|1];
//		cout<<l<<' '<<r<<"!!!!\n";
//		cout<<d[p].rn[0]<<' '<<d[p].rn[1]<<" "<<d[p].rn[2]<<" "<<d[p].rn[3]<<" "<<d[p].rn[4]<<" "<<d[p].rn[5]<<endl;
	}
	void modify(int l,int r,int k,int p) {
		if(l==r) {
			d[p]=node(l,r);
			if(str[l]=='b') {
				d[p].ln[7]=d[p].rn[1]=1;
				for(int i=0;i<=5;++i) {
					if(i==0) d[p].ls[i]=1;
					else d[p].ls[i]=i;
				}
				for(int i=2;i<=7;++i) {
					if(i==2) {
						d[p].rs[i]=7;
						d[p].rv[i]=1;
					}
					else d[p].rs[i]=i;
				}
			}
			else if(str[l]=='e') {
				d[p].ln[6]=d[p].rn[0]=1;
				for(int i=0;i<=5;++i) {
					if(i==1) d[p].ls[i]=2;
					else if(i==5) {
						d[p].ls[i]=0;
						d[p].lv[i]=1;
					}
					else d[p].ls[i]=i;
				}
				for(int i=2;i<=7;++i) {
					if(i==7) d[p].rs[i]=6;
					else if(i==3) d[p].rs[i]=2;
					else d[p].rs[i]=i;
				}
			}
			else if(str[l]=='s') {
				d[p].ln[7]=d[p].rn[0]=1;
				for(int i=0;i<=5;++i) {
					if(i==2) d[p].ls[i]=3;
					else if(i==3) d[p].ls[i]=4;
					else d[p].ls[i]=i;
				}
				for(int i=2;i<=7;++i) {
					if(i==5) d[p].rs[i]=4;
					else if(i==4) d[p].rs[i]=3;
					else d[p].rs[i]=i;
				}
			}
			else if(str[l]=='i') {
				d[p].ln[7]=d[p].rn[0]=1;
				for(int i=0;i<=5;++i) {
					if(i==4) d[p].ls[i]=5;
					else d[p].ls[i]=i;
				}
				for(int i=2;i<=7;++i) {
					if(i==6) d[p].rs[i]=5;
					else d[p].rs[i]=i;
				}
			}
			else {
				d[p].ln[7]=d[p].rn[0]=1;
				for(int i=0;i<=5;++i) d[p].ls[i]=i;
				for(int i=2;i<=7;++i) d[p].rs[i]=i;
			}
//			cout<<l<<' '<<r<<"!!!!\n";
//			cout<<d[p].rn[0]<<' '<<d[p].rn[1]<<" "<<d[p].rn[2]<<" "<<d[p].rn[3]<<" "<<d[p].rn[4]<<" "<<d[p].rn[5]<<endl;
			return;
		}
		int mid=(l+r)>>1;
		if(k<=mid) modify(l,mid,k,p<<1);
		else modify(mid+1,r,k,p<<1|1);
		d[p]=d[p<<1]+d[p<<1|1];
//		cout<<l<<' '<<r<<"!!!!\n";
//		cout<<d[p].rn[0]<<' '<<d[p].rn[1]<<" "<<d[p].rn[2]<<" "<<d[p].rn[3]<<" "<<d[p].rn[4]<<" "<<d[p].rn[5]<<endl;
	}
}SGT;
int n,m,p;
char ch;
pair<int,int> pii;
signed main() {
//	freopen("pareidolia2.in","r",stdin);
//	freopen("pareidolia.out","w",stdout);
	cin>>(str+1);n=strlen(str+1);
	SGT.build(1,n,1);
	printf("%lld\n",SGT.d[1].ans);
	read(m); 
	for(int i=1;i<=m;++i) {
		read(p);ch=getchar();
		while(ch<'a'||ch>'z') ch=getchar();
		str[p]=ch;
		SGT.modify(1,n,p,1);
		printf("%lld\n",SGT.d[1].ans);
	}
	return 0;
}
```
