:::::info[闲话]
很有意思的一个题。
:::::
:::::success[Hint 1]
我们考虑观察性质，考虑每个选中的回文串的长度，然后考虑贪心解决 $n,q\le 5000$ 以及满足特殊性质的部分分。
:::::
:::::success[Hint 2]
观察答案上界，考虑根号分治，同时考虑 Manacher 算法，考虑套用 Hint 1 中的倍增做法，然后得到 $\Theta(n^{1.5}\log n)$ 做法。
:::::
:::::success[Hint 3]
我们考虑去掉 $k\le B$ 部分的 log，我们考虑通过将 $\Theta(n\log n)-\Theta(\log n)$ 平衡为 $\Theta(n)-\Theta(\sqrt n)$ 做到 $\Theta(n\sqrt{n\log n})$。
:::::
:::::success[Hint 4]
我们考虑去掉 $k>B$ 部分的 log，我们考虑通过将 $\Theta(n\log n)-\Theta(\frac nB\log n)$ 平衡为 $\Theta(n\sqrt n)-\Theta(\frac nB)$。
:::::
#### 对应 Hint 1：
我们考虑观察性质，我们考虑到每个选中的回文串的长度要么是 $k$ 要么是 $k+1$，否则的话容易缩短长度。

我们观察到这个东西是可以贪心的，也就是说我们对于每一个位置先判断是否存在从这个位置开始的长度为 $k$ 的回文串，再判断长度为 $k+1$ 的。

直接哈希做可以通过 $n,q\le 5000$，加上一个倍增可以通过特殊性质。
#### 对应 Hint 2：
钦定 $n,q$ 同阶，考虑到我们需要快速求出回文串，那么我们考虑 Manacher 算法，那么这时贪心策略仍然成立。

考虑到答案上界为 $\frac{r-l+1}{k}$，这个东西看上去就很可以根号分治的样子，考虑根号分治，设阈值为 $B$。

当 $k\le B$ 时，我们可以直接通过上文提到的倍增的方法做到 $\Theta(nB\log n)$。

当 $k>B$ 时，我们考虑到我们可以直接将询问离线下来按照 $k$ 排序，然后我们在回答询问的同时维护所有满足条件的回文中心，不断二分答案即可做到 $\Theta(\frac{n^2\log n}B)$。

取 $B=\sqrt n$ 可以做到 $\Theta(n^{1.5}\log n)$。
#### 对应 Hint 3：
我们考虑去掉 $k\le B$ 部分的 log，我们观察到预处理总复杂度为 $\Theta(nB\log n)$ 而询问总复杂度为 $\Theta(n\log n)$，前面的复杂度太高了，我们考虑将 $\Theta(n\log n)-\Theta(\log n)$ 平衡。

我们考虑将倍增更换为分块，设阈值为 $S_1$，我们可以除维护每个位置的下一个回文中心外再维护从这个位置一直到块的末尾的回文中心个数并维护跳出这个块的第一个回文中心，然后我们每次询问的时候先尝试在块之间跳再在块内跳，该复杂度是 $\Theta(nB+n(\frac{n}{S_1}+S_1))$。

取 $B=\sqrt{n\log n},S_1=\sqrt n$ 可以做到总复杂度 $\Theta(n\sqrt{n\log n})$。
#### 对应 Hint 4：
我们考虑去掉 $k>B$ 部分的 log，我们观察到预处理总复杂度为 $\Theta(n\log n)$ 而询问总复杂度为 $\Theta(\frac{n^2\log n}B)$，后面的复杂度太高了，我们考虑将 $\Theta(n\log n)-\Theta(\frac{n\log n}B)$ 平衡。

我们考虑将倍增更换为分块，设阈值为 $S_2$，我们可以除维护每一个位置的下一个回文中心外再维护从某个块开始后面第一个回文中心，然后我们每次跳的时候先尝试在块内跳再尝试在块之间跳，该复杂度是 $\Theta(\frac{n^2}{S_2}+\frac{n^2}{B})$。

取 $B=S_1=S_2=\sqrt n$ 可以做到总复杂度 $\Theta(n\sqrt n)$，朴素卡常即可通过。

这样我们就做完了这道题。
时间复杂度为 $\Theta(n\sqrt n)$，空间复杂度为 $\Theta(n)$。  

:::::success[code]
```cpp
#include<bits/stdc++.h>
#define inl inline
//#define int long long 
#define lll __int128
#define fst ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
#define rep(i,x,y) for(int i=x;i<=(y);++i) 
#define per(i,x,y) for(int i=x;i>=(y);--i)
#define rpr(i,x,y,z) for(int i=x;i<=(y);i+=z)
#define epe(i,x,y,z) for(int i=x;i>=(y);i-=z)
#define repe(i,x,y) for(i=x;i<=(y);++i) 
#define endl '\n'
#define INF 1e18
#define pb push_back
#define pob pop_back
#define pf push_front
#define pof pop_front 
#define fi first
#define se second
#define lcm(x,y) x/__gcd(x,y)*y
#define ull unsigned long long
#define prr make_pair
#define pii pair<int,int> 
#define gt(s) getline(cin,s)
#define at(x,y) for(const auto &x:y)
#define ff fflush(stdout)
#define mt(x,y) memset(x,y,sizeof(x))
#define idg isdigit
#define fp(s) string ssss=s;freopen((ssss+".in").c_str(),"r",stdin);freopen((ssss+\
".out").c_str(),"w",stdout);
#define sstr stringstream 
#define all(x) x.begin(),x.end()
#define mcy(a,b) memcpy(a,b,sizeof(b))
#define ui unsigned
#define si signed
#define eb emplace_back
#define pff(x) ((x)*(x))
#define eush emplace
#define double long double
#define pdi pair<double,int>
#ifdef __unix__
#define gc getchar_unlocked
#else
#define gc _getchar_nolock
#endif
#ifdef __unix__
#define pc putchar_unlocked
#else
#define pc _putchar_nolock
#endif
using namespace std;
const int N=2e5+5,M=1e3+5;
int n,len[N<<1],block[N<<1],bl[M],br[M],nxts[N<<1],nxtb[N<<1],sumb[N<<1],ans[N],idxb[M],idx[N<<1];
bool visb[M];
struct queries{
	int l,r,k,id;
	inl queries(){
		l=r=k=id=0;
	}
	inl queries(int l,int r,int k,int id):l(l),r(r),k(k),id(id){}
}a[N],b[N];
inl void manacher(string s){
	int r=-1,mid=-1;
	rep(i,1,n){
		if(i<=r) len[i]=min(len[(mid<<1)-i],r-i+1);
		else len[i]=1;
		while(s[i-len[i]]==s[i+len[i]]) ++len[i];
		if(i+len[i]-1>r){
			r=i+len[i]-1;
			mid=i;
		}
	}
	rep(i,1,n) --len[i];
}
inl int geted(int pos,int len){
	if(pos+len&1) return pos+len;
	return pos+len+1;
}
inl int getnxt(int x){
	if(x>n) return n+1;
	if(nxts[x]!=n+1) return nxts[x];
	if(block[x]==block[n]) return n+1;
	return nxtb[block[x]+1]; 
}
si main(){
	fst;
	int q,sqt,cnta=0,cntb=0,r=0;
	string s,ss=" #"; 
	cin>>n>>q>>s;
	s=' '+s;
	rep(i,1,n) (ss+=s[i])+='#';
	ss+='$';
	s=ss; 
	n=(int)s.size()-2;
	manacher(s);
	sqt=sqrt(n);
	rep(i,1,n) block[i]=(i-1)/sqt+1;
	rep(i,1,block[n]) bl[i]=(i-1)*sqt+1;
	rep(i,1,block[n]) br[i]=min(i*sqt,n);
	rep(i,1,q){
		int l,r,k;
		cin>>l>>r>>k;
		l=(l<<1)-1;
		r=r<<1|1;
		if(k<=sqt) a[++cnta]=queries(l,r,k,i);
		else b[++cntb]=queries(l,r,k,i);
	}
	sort(a+1,a+cnta+1,[&](queries x,queries y){
		return x.k<y.k;
	});
	rep(k,1,sqt){
		nxts[n+1]=nxtb[n+1]=n+1;
		rep(i,1,n) sumb[i]=0;
		per(i,n,1)
			if(len[i]>=k) nxts[i]=i;
			else nxts[i]=nxts[i+1];
		per(i,n,1)
			if(len[i]>=k){
				sumb[i]=1; 
				if(geted(i,k)+k<=n) nxtb[i]=nxts[geted(i,k)+k];
				else nxtb[i]=n+1;
				if(nxtb[i]<=br[block[i]]){
					sumb[i]+=sumb[nxtb[i]];
					nxtb[i]=nxtb[nxtb[i]];
				}
			}
		while(r<cnta&&a[r+1].k==k){
			++r;
			if(a[r].l+k>n){
				ans[a[r].id]=0;
				continue;
			}
			int now=nxts[a[r].l+k],as=0;
			while(geted(nxtb[now],k)<=a[r].r){
//				cout<<"      "<<a[r].id<<' '<<now<<' '<<geted(nxtb[now],k)<<' '<<sumb[now]<<' '<<a[r].r<<endl;
				as+=sumb[now];
				now=nxtb[now];
			}
			while(geted(now,k)<=a[r].r){
//				cout<<a[r].id<<' '<<now<<' '<<geted(now,k)<<' '<<a[r].r<<endl;
				++as;
				if(geted(now,k)+k>n) break; 
				now=nxts[geted(now,k)+k];
			}
			ans[a[r].id]=as;
		}
	}
	rep(i,1,n) nxts[i]=i;
	rep(i,1,block[n]) nxtb[i]=bl[i];
	sort(b+1,b+cntb+1,[&](queries x,queries y){
		return x.k<y.k;
	});
	rep(i,1,n) idx[i]=i;
	sort(idx+1,idx+n+1,[&](int x,int y){
		return len[x]<len[y];
	});
	r=0;
	rep(i,1,cntb){
		bool flag=0;
		while(r<n&&len[idx[r+1]]<b[i].k){
			++r;
			visb[block[idx[r]]]=1;
			flag=1;
		}
		if(flag){
			rep(j,1,block[n])
				if(visb[j]){
					int val=nxts[br[j]+1];
					nxts[br[j]+1]=n+1;
					per(p,br[j],bl[j])
						if(len[p]>=b[i].k) nxts[p]=p;
						else nxts[p]=nxts[p+1];
					nxts[br[j]+1]=val;
					visb[j]=0;
				}
			nxtb[block[n]+1]=n+1;
			per(j,block[n],1)
				if(nxts[bl[j]]!=n+1) nxtb[j]=nxts[bl[j]];
				else nxtb[j]=nxtb[j+1];
		}
		int now=getnxt(b[i].l+b[i].k),as=0;
//		cout<<b[i].id<<endl;
//		rep(j,1,n) cout<<nxts[j]<<' ';
//		cout<<endl;
//		rep(j,1,block[n]) cout<<nxtb[j]<<' ';
//		cout<<endl;  
		while(geted(now,b[i].k)<=b[i].r){
			++as;
//			cout<<b[i].id<<' '<<now<<' '<<geted(now,b[i].k)<<' '<<b[i].r<<endl; 
			now=getnxt(geted(now,b[i].k)+b[i].k);
		}
		ans[b[i].id]=as;
	}
	rep(i,1,q) cout<<ans[i]<<endl;
	return 0;
} 
```
:::::
