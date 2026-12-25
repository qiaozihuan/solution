很好的一道结论题，发现了之后就是水题了。

发现这个可以进行 $k$ 次翻转操作很不好处理，于是我们先手玩一下这个操作。设一个序列为 $a_l,a_{l+1},...a_x,a_{x+1},...,a_{r-1},a_{r}$。我们先从 $x$ 处进行一次翻转操作，那么得到的序列是：
$$
a_x,a_{x-1},...,a_{l+1},a_l,a_r,a_{r-1},...,a_{x+1}
$$
由于前后颠倒并不影响答案，所以我们将其颠倒。得到了：
$$
a_{x+1},a_{x+2},...,a_r,a_l,a_{l+1},...,a_{x-1},a_x
$$
可以发现，在 $p$ 进行一次翻转操作，相当于将 $[l,p]$ 与 $(p,r]$ 的顺序颠倒一下。有了这个基础，我们可以发现，在一个反转过的序列上再执行一次翻转操作，其实相当于直接在第二次的位置执行翻转操作：
$$
a_{x+1},a_{x+2},...,a_y,a_{y+1},...,a_r,a_l,a_{l+1},...,a_{x-1},a_x
$$
在 $y$ 处进行一次翻转操作，得到了：
$$
a_{y+1},a_{y+2},...,a_r,a_l,a_{l+1},...,a_x,a_{x+1},...,a_{y-1},a_y
$$
所以，执行 $k$ 次操作，其实就相当于执行 $0/1$ 次，只用判断 $k$ 是否大于 $0$ 便可。

若 $k$ 为 $0$，那么答案便是原序列中最长的连续颜色段。若 $k$ 不为 $0$，那么答案要么是原序列中最长的，要么是由开头和结尾拼起来的连续颜色段。这个用一个线段树或者分块维护都行。

分块代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,a[200005],t,siz,l[505],r[505],p[200005],maxn[505],lmax[505],rmax[505],tag[505];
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
inline void modify(const int x,const int y,const int k){
	if(p[x]==p[y]){
		if(tag[p[x]]){
			for(int i=l[p[x]];i<=r[p[y]];++i)a[i]=tag[p[x]];
			tag[p[x]]=0;
		}
		for(int i=x;i<=y;++i)a[i]=k;
		int cnt1=0,cnt2=0,cnt3=0,val=0;
		maxn[p[x]]=0;
		for(int i=l[p[x]];i<=r[p[y]];++i){
			if(a[i]==a[l[p[x]]]&&cnt1==i-l[p[x]])cnt1++;
			if(a[i]!=a[r[p[y]]])cnt2=0;
			else cnt2++;
			if(a[i]!=val){
				val=a[i];
				maxn[p[x]]=max(maxn[p[x]],cnt3);
				cnt3=0;
			}
			cnt3++;
		}
		lmax[p[x]]=cnt1;
		rmax[p[y]]=cnt2;
		maxn[p[x]]=max(maxn[p[x]],cnt3);
	}
	else{
		if(tag[p[x]]){
			for(int i=l[p[x]];i<=r[p[x]];++i)a[i]=tag[p[x]];
			tag[p[x]]=0;
		}
		for(int i=x;i<=r[p[x]];++i)a[i]=k;
		int cnt1=0,cnt2=0,cnt3=0,val=0;
		maxn[p[x]]=0;
		for(int i=l[p[x]];i<=r[p[x]];++i){
			if(a[i]==a[l[p[x]]]&&cnt1==i-l[p[x]])cnt1++;
			if(a[i]!=a[r[p[x]]])cnt2=0;
			else cnt2++;
			if(a[i]!=val){
				val=a[i];
				maxn[p[x]]=max(maxn[p[x]],cnt3);
				cnt3=0;
			}
			cnt3++;
		}
		lmax[p[x]]=cnt1;
		rmax[p[x]]=cnt2;
		maxn[p[x]]=max(maxn[p[x]],cnt3);
		if(tag[p[y]]){
			for(int i=l[p[y]];i<=r[p[y]];++i)a[i]=tag[p[y]];
			tag[p[y]]=0;
		}
		for(int i=l[p[y]];i<=y;++i)a[i]=k;
		cnt1=0,cnt2=0,cnt3=0,val=0;
		maxn[p[y]]=0;
		for(int i=l[p[y]];i<=r[p[y]];++i){
			if(a[i]==a[l[p[y]]]&&cnt1==i-l[p[y]])cnt1++;
			if(a[i]!=a[r[p[y]]])cnt2=0;
			else cnt2++;
			if(a[i]!=val){
				val=a[i];
				maxn[p[y]]=max(maxn[p[y]],cnt3);
				cnt3=0;
			}
			cnt3++;
		}
		lmax[p[y]]=cnt1;
		rmax[p[y]]=cnt2;
		maxn[p[y]]=max(maxn[p[y]],cnt3);
		for(int i=p[x]+1;i<=p[y]-1;++i){
			tag[i]=k;
			a[l[i]]=a[r[i]]=k;
			lmax[i]=rmax[i]=maxn[i]=r[i]-l[i]+1;
		}
	}
}
inline int query(const int x,const int y,const int k){
	int lans=0,rans=0,ans=0,cnt1=0,cnt2=0,cnt3=0,val=0;
	if(p[x]==p[y]){
		if(tag[p[x]])return y-x+1;
		cnt1=cnt2=cnt3=val=0;
		for(int i=x;i<=y;++i){
			if(a[i]==a[x]&&cnt1==i-x)cnt1++;
			if(a[i]!=a[y])cnt2=0;
			else cnt2++;
			if(a[i]!=val){
				val=a[i];
				ans=max(ans,cnt3);
				cnt3=0;
			}
			cnt3++;
		}
		lans=cnt1;
		rans=cnt2;
		ans=max(ans,cnt3);
	}
	else{
		cnt1=cnt2=cnt3=val=0;
		if(tag[p[x]]){
			a[x]=tag[p[x]];
			lans=rans=ans=r[p[x]]-x+1;
		}
		else{
			for(int i=x;i<=r[p[x]];++i){
				if(a[i]==a[x]&&cnt1==i-x)cnt1++;
				if(a[i]!=val){
					val=a[i];
					ans=max(ans,cnt3);
					cnt3=0;
				}
				cnt3++;
			}
			lans=cnt1;
			rans=min(rmax[p[x]],r[p[x]]-x+1);
			ans=max(ans,cnt3);
		}
		for(int i=p[x]+1;i<=p[y]-1;++i){
			ans=max(ans,maxn[i]);
			if(a[r[i-1]]==a[l[i]]){
				ans=max(ans,rans+lmax[i]);
				if(lans==r[i-1]-x+1)lans+=lmax[i];
			}
			if(a[l[i]]==a[r[i-1]]&&rmax[i]==r[i]-l[i]+1)rans+=rmax[i];
			else rans=rmax[i];
		}
		cnt1=cnt2=cnt3=val=0;
		if(a[l[p[y]]]==a[r[p[y]-1]]){
			ans=max(ans,rans+min(lmax[p[y]],y-l[p[y]]+1));
			if(lans==r[p[y]-1]-x+1)lans+=min(lmax[p[y]],y-l[p[y]]+1);
		}
		if(tag[p[y]]){
			ans=max(ans,y-l[p[y]]+1);
			a[y]=tag[p[y]];
			if(a[l[p[y]]]==a[r[p[y]-1]])rans+=y-l[p[y]]+1;
			else rans=y-l[p[y]]+1;
		}
		else{
			for(int i=l[p[y]];i<=y;++i){
				if(a[i]!=a[y])cnt2=0;
				else cnt2++;
				if(a[i]!=val){
					val=a[i];
					ans=max(ans,cnt3);
					cnt3=0;
				}
				cnt3++;
			}
			if(cnt2==y-l[p[y]]+1&&a[l[p[y]]]==a[r[p[y]-1]])rans+=cnt2;
			else rans=cnt2;
			ans=max(ans,cnt3);
		}
	}
	if(k&&a[x]==a[y]&&lans!=y-x+1)ans=max(ans,lans+rans);
	return ans;
}
signed main(){
//	freopen("P5500.in","r",stdin);
//	freopen("P5500.out","w",stdout);
	n=read(),m=read();
	for(int i=1;i<=n;++i)a[i]=read();
	siz=sqrt(n);
	t=n/siz;
	for(int i=1;i<=t;++i){
		l[i]=(i-1)*siz+1;
		r[i]=i*siz;
	}
	if(r[t]!=n){
		t++;
		l[t]=r[t-1]+1;
		r[t]=n;
	}
	for(int i=1;i<=t;++i){
		for(int j=l[i];j<=r[i];++j)p[j]=i;
		int cnt1=0,cnt2=0,cnt3=0,val=0;
		for(int j=l[i];j<=r[i];++j){
			if(a[j]==a[l[i]]&&cnt1==j-l[i])cnt1++;
			if(a[j]!=a[r[i]])cnt2=0;
			else cnt2++;
			if(a[j]!=val){
				val=a[j];
				maxn[i]=max(maxn[i],cnt3);
				cnt3=0;
			}
			cnt3++;
		}
		lmax[i]=cnt1;
		rmax[i]=cnt2;
		maxn[i]=max(maxn[i],cnt3);
	}
	while(m--){
		char op;
		int x,y,k;
		cin>>op;
		x=read(),y=read(),k=read();
		if(op=='R')modify(x,y,k);
		else cout<<query(x,y,k)<<'\n';
	}
	return 0;
}
```
