# Solution

按部就班做题吧。

先想想怎么暴力算一个序列的答案。不妨设 $\rm G$ 出现了偶数次。发现只需要将相应的 $\rm G$ 移到我们需要的位置即可。

假设 $\rm G$ 的两个对应位置是 $p_1$ 和 $p_2$，我们要移到 $x$ 和 $n-x+1$，则答案是 $|p_1-x|+|p_2-(n-x+1)|$，有一个下界是 $|n+1-p_1-p_2|$。而显然存在这样的构造使得每一对数都卡到了下界（看 $\rm G$ 前半段还是后半段在最终序列的同一半边即可。其实我自己做题的时候这一步走了一些弯路，最后灵机一动发现有统一形式）。

直接写个暴力能过 $\rm 36$ 分。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=500+10;
int n;
string S; 
ll ans;
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>S,n=S.size(),S="&"+S;
	ffor(i,1,n) {
		vector<int> a,b;
		ffor(jj,i,n) {
			if(S[jj]=='G') a.push_back(jj);
			else b.push_back(jj);
			if(a.size()%2==0) {ffor(j,0,(int)a.size()/2-1) ans+=abs(i+jj-a[j]-a[a.size()-j-1]);}
			else if(b.size()%2==0) {ffor(j,0,(int)b.size()/2-1) ans+=abs(i+jj-b[j]-b[b.size()-j-1]);}
			else ans--;
		}
	}
	cout<<ans;
	return 0;
}
```

比如我们固定 $\rm G$ 去算，发现可以直接枚举整个序列的中心，往两边不断扩展。只有向可重集 $S$ 中插入元素，查询 $\sum_{u \in S} |u-v|$ 两种操作，直接使用树状数组维护即可，复杂度 $O(n^2 \log n)$。

由于有很多线段之类的东西，自带小常数。

哦如果区间中颜色全部相同要特判一下。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=7500+10;
int n,ans[MAXN][MAXN];
string S;
int cnt[MAXN<<1],sum[MAXN<<1],acnt,asum;
void update(int pos,int v) {acnt++,asum+=v;while(pos<=n+n) cnt[pos]++,sum[pos]+=v,pos+=pos&-pos;return ;}
pair<int,int> query(int pos) {int c=0,s=0;while(pos) c+=cnt[pos],s+=sum[pos],pos-=pos&-pos;return {c,s};}
int calc(int val) {
	auto pr=query(val);
	return asum-2*pr.second+(-acnt+2*pr.first)*val;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	memset(ans,-1,sizeof(ans));
	cin>>S,n=S.size(),S="&"+S;
	vector<int> a,b;
	a.push_back(0),b.push_back(0);
	ffor(i,1,n) if(S[i]=='H') a.push_back(i); else b.push_back(i);
	a.push_back(n+1),b.push_back(n+1);
	ffor(i,1,n) ans[i][i]=0;
	ffor(i,1,(int)a.size()-3) {
		int l=i,r=i+1;
		acnt=asum=0,memset(cnt,0,sizeof(cnt)),memset(sum,0,sizeof(sum));
		while(l>=1&&r<a.size()-1) {
			update(a[l]+a[r],a[l]+a[r]);
			ffor(ll,a[l-1]+1,a[l]) ffor(rr,a[r],a[r+1]-1) ans[ll][rr]=calc(ll+rr);
			l--,r++;
		}
	}
	ffor(i,1,(int)b.size()-3) {
		int l=i,r=i+1;
		acnt=asum=0,memset(cnt,0,sizeof(cnt)),memset(sum,0,sizeof(sum));
		while(l>=1&&r<b.size()-1) {
			update(b[l]+b[r],b[l]+b[r]);
			ffor(ll,b[l-1]+1,b[l]) ffor(rr,b[r],b[r+1]-1) ans[ll][rr]=calc(ll+rr);
			l--,r++;
		}
	}
	ffor(i,0,a.size()-2) ffor(l,a[i]+1,a[i+1]-1) ffor(r,l,a[i+1]-1) ans[l][r]=0;
	ffor(i,0,b.size()-2) ffor(l,b[i]+1,b[i+1]-1) ffor(r,l,b[i+1]-1) ans[l][r]=0;
	long long res=0;
	ffor(i,1,n) ffor(j,i,n) res+=ans[i][j];
	cout<<res;
	return 0;
}
```

不过这太不牛了，能做到 $O(n^2)$ 吗？

发现在查询的过程中，所需要的值的移动量之和为 $O(n^2)$。那么直接使用类似莫队的技巧，直接微调即可。代码懒得写。
