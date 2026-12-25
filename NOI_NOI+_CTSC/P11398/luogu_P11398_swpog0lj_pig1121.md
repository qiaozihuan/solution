权值是带权前缀众数，启发我们使用分块。

一种想法是套用 [P4168 [Violet] 蒲公英](https://www.luogu.com.cn/problem/P4168) 的做法，对序列根号分块并记录块结尾的前缀 $cnt$ 和众数，查询时以上一块的 $cnt$ 和众数为基础增量更新答案，复杂度 $O(n\sqrt n)-O(\sqrt n)-O(\sqrt n)$ 。由于题目需要后缀答案异或和~~这东西不太可能有什么性质~~，需要枚举 $k$ ，查询总复杂度为 $O(\sum k\sqrt n)$ ，在 $\sum k\leq 5\times10^7$ 时显然不可接受。

$10^7$ 的数量级基本意味着需要线性/均摊线性查询。尝试进一步分析时间开销，由于我们处理了前缀和，时间开销只包含对散块的增量更新。考虑到每次查询的 $k$ 是枚举一段后缀，实际上我们对同一块内的答案做了大量的重复更新（$[l,x]$ 区间对答案的贡献在枚举 $n-k+1\in(x,r]$ 时被重复枚举计算）故我们可以对同一块内的答案统一顺序计算，具体地，在实现上，倒序枚举 $n-k+1$ 所在的块，在块内顺序枚举 $n-k+1$，由 $n-k$ 的答案递推到 $n-k+1$。这样每次查询的开销为 $O(k_i+B)$，加上块长是因为有可能答案位于散块，此时也要按整块递推计算。总复杂度 $O((n+m)\sqrt n +\sum k)$。~~卡卡常应该能过~~但我没过。

不会卡常，只好继续优化算法。

每次查询固定一个 $B=\sqrt n$  还是太慢了，能不能块长小点？

预处理 $\lfloor \frac n B\rfloor=\sqrt n$ 个块端点还是太慢了，能不能少点块？

诶这两要求好像互相矛盾怎么办？

不对！

平时分块取 $\sqrt n$ 为块长是因为**查询**复杂度为 $O(cnt_B+B)$（$cnt_B$ 为访问的整块数），但我们的做法查询复杂度貌似是 $O(k+B)$……

那我直接令 $B_{pos_k}=O(k)$ 的量级，查询不就是 $O(k)$ 的了吗？

令 $B_i$ 为从右往左第 $i$ 块长度（$0$ 起点）。大概写成递推柿子就是 $B_i=\sum_{j<i} B_j$，令 $B_0=1$，解得 $B_i=2^{i-1}$、$\sum^i_{0}B_j=2^i$，所以总块数也是 $O(\log n)$。

这下复杂度就是 $O(n\log n+m+\sum k)$ 了，稳过。

`O2+getchar_unlocked()` 总用时 4.91s，截止 $2025.8.8$ 暂列最优解第一。

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
#define gc getchar_unlocked
using namespace std;
void read(int&x){
	x=0;
	char ch=gc();
	while(ch<'0'||'9'<ch)ch=gc();
	while('0'<=ch&&ch<='9'){
		x=(x<<1)+(x<<3)+(ch^48);
		ch=gc();
	}
}
int a[300005],b[300005];
int cnt[30][300005],as[30];
int lg[300005];
int tp[300005];
#define ps(i) (lg[i-1]+1)
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	int T,n,m;
	read(T);read(n);read(m);
	lg[0]=-1;
	for(int i=1;i<=n;i++)lg[i]=lg[i>>1]+1;
	for(int i=1;i<=n;i++){
		read(a[i]);read(b[i]);
		for(int j=ps(n-i+1);j>=0;j--){
			cnt[j][b[i]]+=a[i]; 
			if(cnt[j][as[j]]<cnt[j][b[i]]||cnt[j][as[j]]==cnt[j][b[i]]&&b[i]>as[j]){
				as[j]=b[i];
			}
		}
	}
	while(m--){
		int op,x,y;
		read(op);read(x);
		if(op==1){
			read(y);
			a[x]+=y;
			for(int j=ps(n-x+1);j>=0;j--){
				cnt[j][b[x]]+=y;
				if(cnt[j][as[j]]<cnt[j][b[x]]||cnt[j][as[j]]==cnt[j][b[x]]&&b[x]>as[j]){
					as[j]=b[x];
				}
			}
		}
		else{
			int res=as[0]*a[n];
			if(res==x){
				cout<<1<<endl;
				continue;
			}
			for(int j=1;j<=ps(n);j++){
				int lp=max(1ll,n-(1<<j)+1),rp=n-(1<<j-1);
				tp[lp-1]=as[j+1];
				for(int i=lp;i<=rp;i++){
					cnt[j+1][b[i]]+=a[i];
					if(cnt[j+1][tp[i-1]]<cnt[j+1][b[i]]||cnt[j+1][tp[i-1]]==cnt[j+1][b[i]]&&b[i]>tp[i-1]){
						tp[i]=b[i];
					}
					else tp[i]=tp[i-1];
				}
				for(int i=lp;i<=rp;i++)cnt[j+1][b[i]]-=a[i];
				for(int i=rp;i>=lp;i--){
					res^=(tp[i]*a[i]);
					if(res==x){
						cout<<n-i+1<<endl;
						break;
					}
				}
				if(res==x)break;
			}
		}
	}
	return 0;
}
```
