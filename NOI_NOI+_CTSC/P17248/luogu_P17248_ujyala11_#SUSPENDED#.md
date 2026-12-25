写代码 1 h，调代码 114514 d。

令 $p=998,244,353$。

容易发现一个性质：若 $a,b>1$，则 $a\oplus b\le a+b\le a\times b$，于是把大于一的数单独分一定优。

然后看 $1$，我们发现当 $a$ 为偶数时 $1\oplus a=1+a>1\times a$，想到把 $1$ 和偶数分一起。

具体的，显然 $1$ 分给尽量小的偶数更优。考虑维护：

- 区间积
- 区间 $1$ 的个数
- 区间任意前 $k$ 小的偶数 $\frac{x+1}{x}$ 的积。

前两个可以用前缀和解决。最后一个可以使用可持久化线段树解决。

这个题最恶心的其实是值域：$a_i$ 可能为 $p$ 或 $p-1$，因此 $a_i,\frac{a_i+1}{a_i}$ 可能没有逆元，需要对这两种情况特殊处理。

时间复杂度 $O(n\log p)$。显然可以做到 $O(n\log n)$，不过没啥区别就是了。

:::success[AC code]
```cpp
int qpow(int x,int y,int p) {
	int res=1;
	while(y) {
		if(y&1) res=1ll*res*x%p;
		x=1ll*x*x%p;
		y>>=1;
	}
	return res;
}
const int N=5e5+8;
const int p=998244353;
int n,q;
int len,b[N];//偶数离散化
int a[N];
struct SGT {
#define mid ((l+r)>>1)
	int tot,rt[N];
	struct node {
		int ls,rs;
		ll prod[2];//偶数+1/偶数的积/逆元
		int cnt;//偶数个数
		int _cntp;//p-1个数
	}t[N*20];
	void upd(int &o,int pre,int l,int r,int pos,int v,int inv) {
		t[o=++tot]=t[pre];
		t[o].cnt++;
		if(v==0) t[o]._cntp++;//为p-1
		else {
			t[o].prod[0]=t[o].prod[0]*v%p;
			t[o].prod[1]=t[o].prod[1]*inv%p;
		}
		if(l==r) return ;
		if(pos<=mid) upd(t[o].ls,t[pre].ls,l,mid,pos,v,inv);
		else upd(t[o].rs,t[pre].rs,mid+1,r,pos,v,inv);
	}
	ll qry(int pre,int suf,int l,int r,int k) {
		if(l>r||k<=0) return 1;
		if(l==r) {
			if(t[suf]._cntp-t[pre]._cntp) return 0;
			return qpow(1ll*(b[l]+1)*qpow(b[l],p-2,p)%p,k,p);
		}
		int tmp=t[t[suf].ls].cnt-t[t[pre].ls].cnt;
		if(tmp>=k) return qry(t[pre].ls,t[suf].ls,l,mid,k);
		if(t[t[suf].ls]._cntp-t[t[pre].ls]._cntp) return 0;
		return 1ll*t[t[suf].ls].prod[0]*t[t[pre].ls].prod[1]%p
		*qry(t[pre].rs,t[suf].rs,mid+1,r,k-tmp)%p;
	}
}sgt;
int cnt0[N];//0的个数
int cnt1[N];//1的个数
ll prod[N];//前缀积
int cntp[N];//p的个数
int main()
{
	read(n);read(q);
	prod[0]=1;
	rep(i,1,n) {
		read(a[i]);
		prod[i]=prod[i-1];
		cnt0[i]=cnt0[i-1];
		cnt1[i]=cnt1[i-1];
		cntp[i]=cntp[i-1];
		if(a[i]!=p&&a[i]) prod[i]=1ll*prod[i]*a[i]%p;
		if(a[i]==p) cntp[i]++;
		if(a[i]==0) cnt0[i]++;
		else if(!(a[i]&1)) b[++len]=a[i]; 
		if(a[i]==1) cnt1[i]++;
	}
	
	sort(b+1,b+len+1);
	len=unique(b+1,b+len+1)-b-1;
	sgt.t[0].prod[0]=sgt.t[0].prod[1]=1;
	rep(i,1,n) {
		if(!(a[i]&1)&&a[i]) {
			int pos=lower_bound(b+1,b+len+1,a[i])-b;
			sgt.upd(sgt.rt[i],sgt.rt[i-1],1,len,pos,1ll*(a[i]+1)*qpow(a[i],p-2,p)%p
					,qpow(1ll*(a[i]+1)*qpow(a[i],p-2,p)%p,p-2,p));
		}
		else sgt.rt[i]=sgt.rt[i-1];
	}
	while(q--) {
		int x,y;
		read(x);read(y);
		if(cnt0[y]-cnt0[x-1]==y-x+1||cntp[y]-cntp[x-1]) {
			puts("0");
			continue;
		}
		ll pr=1ll*prod[y]*qpow(prod[x-1],p-2,p)%p;
		//	cout<<pr<<" ";
		int k=min(cnt1[y]-cnt1[x-1],
				  sgt.t[sgt.rt[y]].cnt-sgt.t[sgt.rt[x-1]].cnt);
		ll tmp=sgt.qry(sgt.rt[x-1],sgt.rt[y],1,len,k);
		print(1ll*pr*tmp%p);print('\n');
	}
	return 0;
}

```
:::
