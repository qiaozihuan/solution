### 前置知识
- [线段树 1](https://www.luogu.com.cn/problem/P3372)
- [教主的魔法](https://www.luogu.com.cn/problem/P2801)
---

### 解题思路
首先，如果这题只在序列上修改和做区间 rank，那么就是很典的一道题。我们维护一个块内有序数组，修改的时候散块暴力加并重新排序，整块打标记；查询的时候散块暴力找，整块二分即可。

然而，这种做法直接搬到这道题上是行不通的。原因是线段树上每个节点的长度有可能不同，从而导致整块打标记的时候会乱序掉。既然和每个节点的长度有关，我们经过分析可以发现一个很有趣的性质：在长度为 $n$ 的序列上建一棵线段树，长度的种类只可能有 $2\log n$ 种。再结合我们上文中对为什么不行的分析，我们可以对于每一种线段树长度进行分块，然后做一开始提到的方法便可。

---

### 时间复杂度分析
上面的方法看起来是在原基础上多了一个 $\log n$ 对吧？但是我们可以发现线段树的总节点数也就 $2n$，所以其实总时间复杂度也是 $O(n\sqrt n\log n)$ 的，只是常数的问题。

---

### 代码
```cpp
#include<bits/stdc++.h>
#define max(a,b) (a>b?a:b)
#define min(a,b) (a<b?a:b)
#define int long long
using namespace std;
int n,m,mp[1000005],tot;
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
struct fenkuai{
	int cnt,len,t,siz,l[405],r[405],tag[405],lmax[405],rmax[405];
	struct node{
		int l,r,val;
		bool operator < (const node &x)const{
			return val<x.val;
		}
	}b[100005];
	void init(){
		t=sqrt(cnt);
		t=max(t,1);
		siz=cnt/t;
		for(int i=1;i<=t;++i){
			l[i]=(i-1)*siz+1;
			r[i]=i*siz;
		}
		if(r[t]!=cnt){
			t++;
			l[t]=r[t-1]+1;
			r[t]=cnt;
		}
		for(int i=1;i<=t;++i){
			lmax[i]=b[l[i]].l;
			rmax[i]=b[r[i]].r;
		}
	}
	void modify(int x,int y,int k){
		int l1=1,r1=t,mid;
		while(l1<=r1){
			mid=(l1+r1)>>1;
			if(rmax[mid]<x)l1=mid+1;
			else r1=mid-1;
		}
		int id=l1;
		if(lmax[id]<=x&&rmax[id]>=y){
			for(int i=l[id];i<=r[id];++i){
				if(b[i].l<=y&&b[i].r>=x){
					b[i].val+=(min(y,b[i].r)-max(x,b[i].l)+1)*k;
				}
			}
			sort(b+l[id],b+r[id]+1);
		}
		else{
			for(int i=l[id];i<=r[id];++i){
				if(b[i].l<=y&&b[i].r>=x){
					b[i].val+=(min(y,b[i].r)-max(x,b[i].l)+1)*k;
				}
			}
			sort(b+l[id],b+r[id]+1);
			id++;
			while(rmax[id]<y&&id<t){
				tag[id]+=k;
				id++;
			}
			for(int i=l[id];i<=r[id];++i){
				if(b[i].l<=y&&b[i].r>=x){
					b[i].val+=(min(y,b[i].r)-max(x,b[i].l)+1)*k;
				}
			}
			sort(b+l[id],b+r[id]+1);
		}
	}
	int query(int x,int y,int k){
		int l1=1,r1=t,mid,ans=0;
		while(l1<=r1){
			mid=(l1+r1)>>1;
			if(rmax[mid]<x)l1=mid+1;
			else r1=mid-1;
		}
		int id=l1;
		if(lmax[id]<=x&&rmax[id]>=y){
			for(int i=l[id];i<=r[id];++i){
				if(x<=b[i].l&&b[i].r<=y&&b[i].val+tag[id]*len<=k){
					ans++;
				}
			}
		}
		else{
			for(int i=l[id];i<=r[id];++i){
				if(x<=b[i].l&&b[i].r<=y&&b[i].val+tag[id]*len<=k){
					ans++;
				}
			}
			id++;
			while(rmax[id]<y&&id<t){
				if(b[l[id]].val+tag[id]*len>k){
					id++;
					continue;
				}
				if(b[r[id]].val+tag[id]*len<=k){
					ans+=r[id]-l[id]+1;
					id++;
					continue;
				}
				int l2=l[id],r2=r[id];
				while(l2<=r2){
					mid=(l2+r2)>>1;
					if(b[mid].val+tag[id]*len<=k)l2=mid+1;
					else r2=mid-1;
				}
				if(b[r2].val+tag[id]*len<=k)ans+=r2-l[id]+1;
				id++;
			}
			for(int i=l[id];i<=r[id];++i){
				if(x<=b[i].l&&b[i].r<=y&&b[i].val+tag[id]*len<=k){
					ans++;
				}
			}
		}
		return ans;
	}
}a[45];
void build(int s,int t){
	if(!mp[t-s+1]){
		mp[t-s+1]=++tot;
		a[tot].len=t-s+1;
	}
	int id=mp[t-s+1];
	a[id].cnt++;
	a[id].b[a[id].cnt].l=s;
	a[id].b[a[id].cnt].r=t;
	if(s==t)return;
	int mid=(s+t)>>1;
	build(s,mid);
	build(mid+1,t);
}
void modify(int x,int y,int k){
	for(int i=1;i<=tot;++i){
		a[i].modify(x,y,k);
	}
}
int query(int x,int y,int k){
	int ans=0;
	for(int i=1;i<=tot;++i){
		ans+=a[i].query(x,y,k);
	}
	return ans;
}
signed main(){
	n=read(),m=read();
	build(1,n);
	for(int i=1;i<=tot;++i)a[i].init();
	while(m--){
		int op=read(),x=read(),y=read(),k=read();
		if(op==1)modify(x,y,k);
		else cout<<query(x,y,k)<<'\n';
	}
	return 0;
}
```
### Tips
- 虽然在序列上的那题不用开 long long，但是这道题还有个维护全局和的东西，所以要开。
- 若对代码中有不理解之处可以私信问。
