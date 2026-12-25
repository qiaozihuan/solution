感觉这题十分神秘啊。

两个难点：发现性质、二分细节。

首先一个~~比较显然的~~观察是 $F(l,r+1)-F(l,r) \leq 1$。

然后我们发现 $G(|\{F(l,i)\}_{i=c}^d|) = F(l,d)-F(l,c)+1$。

:::success[证明]
我们发现在 $[c,d]$ 中，每多出现一个新数，$F$ 的值就会加一，所以其具有可减性。  
为了兼容在第 $c$ 位就出现一个新数，我们需要多减一位，并在最后加 $1$。
:::

改写 $G(|\{F(l,i)\}_{i=c}^d|)$ 为 $G(l)$，其意义不变，仍为 $F(l,d)-F(l,c)+1$。

原来的要求的式子变成了：

$$
\sum_{i=l}^r [e \leq G(i) \leq f]
$$

我们发现 $0 \leq G(l+1)-G(l) \leq 1$。

:::success[证明]
改写原不等式为 $0 \leq F(l+1,d)-F(l+1,c)-F(l,d)+F(l,c) \leq 1$。

- 若 $s_l$ 不在 $[l+1,d]$ 中出现，则 $F(l+1,d)-F(l,d) = F(l+1,c)-F(l,c) = -1$，因此 $G(l+1)-G(l) = 0$。
- 若 $s_l$ 在 $[l+1,c]$ 中出现，则 $F(l+1,d)-F(l,d) = F(l+1,c)-F(l,c) = 0$，因此 $G(l+1)-G(l) = 0$。
- 若 $s_l$ 仅在 $[c+1,d]$ 中出现，则 $F(l+1,d)-F(l,d) = 0$ 且 $F(l+1,c)-F(l,c) = -1$，因此 $G(l+1)-G(l) = 1$。

综上，$0 \leq G(l+1)-G(l) \leq 1$。
:::

所以我们得出了一个重要的结论：**$G$ 随 $l$ 单调不减**。

然后我们二分出两个端点就行了。

然后轻微卡常，加个快读快写就行。

:::info[code]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
namespace fastIO{char *p1,*p2,buf[100000];inline void read(int&n){int x=0,f=1;char ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);while(ch<48||ch>57){if(ch=='-'){f=-1;}ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);}while(ch>=48&&ch<=57){x=(x<<3)+(x<<1)+(ch^48),ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);}n=x*f;}inline void read(string&s){s="";char ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);while(ch==' '||ch=='\n'){ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);}while(ch!=' '&&ch!='\n'){s+=ch,ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);}}inline void read(char&ch){ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);while(ch==' '||ch=='\n'){ch=(p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++);}}inline void write(int x){if(x<0){putchar('-'),x=-x;}if(x>9){write(x/10);}putchar(x%10+'0');return;}inline void write(const string&s){for(int i=0;i<(int)s.size();++i){putchar(s[i]);}}inline void write(const char&c){putchar(c);}}using namespace fastIO;
constexpr int N = 3e5+2;
int n,q,s[N],lsh[N],len = 0,head[N],nxt[N];
int tmp[4];
namespace Persistent_SegmentTree{
	int tot = 0,rt[N],ls[N<<5],rs[N<<5],sum[N<<5];
	int build(const int &l,const int &r){
		int root = ++tot;
		if(l == r){
			return root;
		}
		int mid = (l+r)>>1;
		ls[root] = build(l,mid);
		rs[root] = build(mid+1,r);
		return root;
	}
	int update(const int &k,const int &l,const int &r,const int &root){
		int dir = ++tot;
		ls[dir] = ls[root],rs[dir] = rs[root],sum[dir] = sum[root]+1;
		if(l == r){
			return dir;
		}
		int mid = (l+r)>>1;
		if(k<=mid){
			ls[dir] = update(k,l,mid,ls[dir]);
		}else{
			rs[dir] = update(k,mid+1,r,rs[dir]);
		}
		return dir;
	}
	int query(const int &u,const int &v,const int &l,const int &r,const int &k){
		if(l == r){
			return sum[v]-sum[u];
		}
		int mid = (l+r)>>1;
		if(k<=mid){
			return query(ls[u],ls[v],l,mid,k)+sum[rs[v]]-sum[rs[u]];
		}else{
			return query(rs[u],rs[v],mid+1,r,k);
		}
	}
}using namespace Persistent_SegmentTree;
inline int F(const int &l,const int &r){
	return query(rt[l-1],rt[r],1,n+1,r+1);
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	read(n),read(q);
	for(int i = 1;i<=n;++i){
		read(s[i]);
		lsh[++len] = s[i];
	}
	stable_sort(lsh+1,lsh+len+1);
	len = unique(lsh+1,lsh+len+1)-lsh-1;
	for(int i = 1;i<=n;++i){
		s[i] = lower_bound(lsh+1,lsh+len+1,s[i])-lsh;
		if(head[s[i]]){
			nxt[head[s[i]]] = i;
		}
		head[s[i]] = i;
	}
	for(int i = 1;i<=n;++i){
		if(!nxt[i]){
			nxt[i] = n+1;
		}
		rt[i] = update(nxt[i],1,n+1,rt[i-1]);
	}
	int lastans = 0;
	while(q--){
		for(int i = 0;i<4;++i){
			read(tmp[i]);
			tmp[i] = (tmp[i]+lastans)%n+1;
		}
		stable_sort(tmp,tmp+4);
		int a = tmp[0],b = tmp[1],c = tmp[2],d = tmp[3],e,f;
		read(e),read(f);
		if(F(a,d)-F(a,c)+1>f||F(b,d)-F(b,c)+1<e){
			lastans = 0;
			write("0\n");
			continue;
		}
		int l = a-1,r = b;
		lastans = -1;
		while(l<r){
			int mid = (l+r+1)>>1;
			if(mid == a-1||F(mid,d)-F(mid,c)+1<e){
				l = mid;
			}else{
				r = mid-1;
			}
		}
		lastans-=l;
		l = a,r = b+1;
		while(l<r){
			int mid = (l+r)>>1;
			if(mid == b+1||F(mid,d)-F(mid,c)+1>f){
				r = mid;
			}else{
				l = mid+1;
			}
		}
		lastans+=l;
		write(lastans),write('\n');
	}
	return 0;
}
```
:::
