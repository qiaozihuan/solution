你说的对但是我单 $\log$ 草过去了。

一个比较明显的贪心是从大到小填充。

一个明显的观察点是一个数最多被左右各利用一次。

场上贪心的感性证明大概是：如果我们能调控让尽量大的被利用上，那我们也会有策略让小的被利用上，因此从大到小削减 $k$，如果发现 $k$ 没被删完就说明无解。

考虑怎么维护这个事情，首先 $n$ 不会产生贡献，$1$ 也不会。

我们记录每个元素左右能否被利用。

枚举每个元素，比它大的元素都被加入进去，所以可以看看它放进去所能产生的最大贡献。

我们用 $\texttt{set}$ 维护一下哪些位置可以产生贡献，选择最大的且 $\le k$ 且 $\ne k-1$ 的，第一个限制是贪心，第二个限制是废话，第三个限制是因为 $1$ 无法产生贡献。

然后把 $x$ 插入链表中，维护一下左右的情况，对应贡献削减，以及候选点的集合。

场上一开始用了 $\texttt{multiset}$ 后来意识到额外开一个东西存储一下候选元素的剩余使用次数，可以把 $\texttt{set}$ 的使用减少一半，直接缩了一半常数草过去了。


```cpp
#include<bits/stdc++.h>
using namespace std;
int T,C;
int n;
long long k;
int L[2000001];
int R[2000001];
int pl[2000001];
int pr[2000001];
int cnt[2000001];
set<int>s;
 
inline void clear(){
	s.clear();
	for (int i=0;i<=n;i++){
		L[i]=0;
		R[i]=0;
		pl[i]=0;
		pr[i]=0;
		cnt[i]=0;
	}
	return;
}
inline void solve(){
	cin>>n>>k;
	clear();
	if (n==1){
		if (!k){
			cout<<1<<"\n";
			return;
		}
		else{
			cout<<-1<<"\n";
			return;
		}
	}
	
	L[n]=0;
	R[n]=n-1;
	L[n-1]=n;
	R[n-1]=0;
	cnt[n-1]=1;
	int rt=n;
    pl[n-1]=1;
    s.insert(n-1);
	
	for (register int x=n-2;x>=1;x--){
        if (k==0){
            L[x]=0;
            R[x]=rt;
            L[rt]=x;
            rt=x;
            pr[x]=1;
            continue;
        }

        int v=0;
        if (s.size()){
        	if (k>n){
        		v=(*s.rbegin());
			}
			else{
				set<int>::iterator it=s.upper_bound(k);
		        if (it==s.end()){
		        	--it;
				}
		        while (it!=s.begin() && (*it)>k){
		        	it--;
				}
		        while(it!=s.begin() && (*it)==k-1){
		        	it--;
				}
		        if ((*it)>=2 && (*it)!=k-1 && (*it)<=k){
		        	v=(*it);
				}
			}
		}
        if (v>0){
            k-=v;
            if (pl[v]){
                L[x]=L[v];
                R[x]=v;
                if (L[v]){
                	R[L[v]]=x;
				}
                else{
                	rt=x;
				}
                L[v]=x;
                pl[v]=0;
                cnt[v]--;
                if (cnt[v]==0){
                	s.erase(v);
				}
				if (L[x]){
					pl[x]=1;
				}
				pr[x]=1; 
			}
			else{
                R[x]=R[v];
                L[x]=v;
                if (R[v]){
                	L[R[v]]=x;
				}
                R[v]=x;
                pr[v]=0;
                cnt[v]--;
                if (cnt[v]==0){
                	s.erase(v);
				}
                pl[x]=1; 
                if (R[x]){
                	pr[x]=1;
				}
            }
            if (pl[x] || pr[x]){
            	if (x<=k){
            		s.insert(x);
				}
			}
			cnt[x]=pl[x]+pr[x];
        }
		else{
            L[x]=0;
            R[x]=rt;
            L[rt]=x;
            rt=x;
            pr[x]=1;
            if (x<=k){
            	s.insert(x);
			}
        }
    }
    if (k){
    	cout<<-1<<"\n";
    	return;
	}
	while (rt){
		cout<<rt<<' ';
		rt=R[rt];
	}
	cout<<'\n';
	return;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>T>>C;
	for (register int i=1;i<=T;i++){
		solve();
	}
	return 0;
}
```
