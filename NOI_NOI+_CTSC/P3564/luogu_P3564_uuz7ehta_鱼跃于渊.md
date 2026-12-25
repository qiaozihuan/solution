## 做法
对于区间 $[l,r]$，我们首先考虑从左往右的限制，用 $p1$ 表示 $\texttt{p}$ 的数量，用 $p2$ 表示 $\texttt{j}$ 的数量。那么当我们从左往右扫时，若 $p1<p2$，则当前部分不合法，退出循环。  
再考虑从右往左的限制，用 $s1$ 表示 $\texttt{p}$ 的数量，用 $s2$ 表示 $\texttt{j}$ 的数量。那么当我们从左往右扫时，若 $s1 \ge s2$，则当前部分符合条件，用 $flag$ 记录当前位置，再将 $s1$ 和 $s2$ 都清零。  
当循环结束时，如果 $flag$ 记录了合法位置，则答案 $ans$ 更新为 $\max(ans,flag-l+1)$。然后令 $l=flag+1$，继续上面的流程，一直到 $l>r$ 为止。  
这个玄学做法的时间复杂度大约为 $O(n)$，我不会证明，不过本地跑 $10^8$ 的随机数据也才用时 1.5s。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e6+5;
char s[N];
int n,w,ans,l,r,p1,p2,s1,s2,flag;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>(s+1);l=1;r=n;
	while(s[l]=='j') l++;
	while(s[r]=='j') r--;
	while(l<=r){
		flag=-1;p1=p2=s1=s2=0;
		for(int i=l;i<=r;i++){
			if(s[i]=='p'){
				p1++;s1++;
			}else{
				p2++;s2++;
			}
			if(p1<p2) break;
			if(s1>=s2){
				s1=s2=0;flag=i;
			}
		}
		if(flag!=-1){
			ans=max(ans,flag-l+1);
			l=flag+1;
		}
		while(s[l]=='j') l++;
	}
	cout<<ans<<'\n';
	return 0;
}
```
