这是一篇达芬做法。

考虑分讨：

- 若操作区间满足 $l=r$，即没操作：直接暴力枚举回文中心暴力算长度即可。

- 若操作区间和回文中心无交：不失一般性地令操作区间在回文中心的右边。

  以 $\tt {\color{blue}853}{\color{red}212}{\color{blue}\underline{53}78}$ 为例，首先先找到原串以 $\tt{\color{red}1}$ 为回文中心的极长回文串，即 $\tt{\color{red}212}$。然后开始枚举不操作的那边，即枚举 $\tt {\color{blue}3\rightarrow 5\rightarrow 8}$，并维护此时的操作区间，如果该数在目前操作区间中未出现，那么向右扩展到该数出现。

  如果扩展的同时出现了比当前数小的数，或是原来的区间已经有比当前数小的且没被之前枚举过的数匹配的，那么这就倒闭了，因为右边相应位置会偏小。还有就是在操作区间对称的位置的值是单调的，不单调也倒闭，原因显然。

  以上不合法条件可以简单地用桶和双指针维护。

  注意特判形如 $\tt {\color{green}927}{\color{blue}64}{\color{red}212}{\color{blue}\underline{64}}{\color{green}729}$ 的情况，即操作区间外侧还有可以匹配上的回文串。同时注意奇偶回文串的分讨。

- 若操作区间和回文中心无交：此时一定存在一种方案使得回文中心被操作区间包含，因为回文中心就是最小/大值，仍然不失一般性地令操作区间相对在回文中心的右边。

  以 $\tt {\color{blue}853}{\color{red}1}{\color{blue}53}{\color{red}1}{\color{blue}87}{\color{red}1}$ 为例，此时 $\tt\color{red} 1$ 是最小值，相应地，也就是回文中心。操作大体和上一种情况类似，在左边枚举，并扩展操作区间，如果区间中出现了比当前数小的且没被之前枚举过的数匹配的同时**不为最小值**的数，那么就倒闭了，注意操作 $\tt {\color{red}1}{\color{blue}53}{\color{red}1}$ 并不会使上面的例子倒闭。

  以上不合法条件可以简单地用桶和双指针维护。

  但是发现这样似乎漏了一些情况，考虑对于 $\tt\color{blue}53$ 来说，最优的操作区间其实是 $\tt {\color{red}1}{\color{blue}53}{\color{red}1}{\color{blue}87}{\color{red}1}$，因为后面的 $\tt \color{red}1$ 到前面了。

  所以事实上，真正的最优操作区间是在保证**对于当前段**合法的情况下尽可能向右操作的区间，这个直接 $O(n^3)$ 实现可以就迅速冲过去（指 70ms），但是题解需要时间复杂度正确，所以离线下来再在单调栈上二分，这样就是 $O(n^2\log n)$ 的。应该有聪明的 $O(n^2)$ 实现，但是我比较蠢。

  注意特判操作区间外侧还有可以匹配上的回文串的情况。

写的简直是坨⑩。

```cpp
#include<bits/stdc++.h>

using namespace std;

#define endl '\n'
const int N=3e3+9;

int a[N],cnt[N],o[N],n,v;
vector<array<int,2>> q[N];
inline void Work(int &ans){
	for(int i=1;i<=n;i++){
		int p=0;
		while(i+p<=n&&i-p>=1&&a[i+p]==a[i-p]) p++;
		ans=max(ans,p-1<<1|1);
		if(i+p>n||i-p<1) continue ;
		bool err=0;
		int j=i-p,k=i+p,lst=0;
		while(j>=1){
			cnt[a[j]]--;
			for(int t=lst;t<a[j];t++) err|=cnt[t];
			if(err) break ;
			if(a[j]<lst){
				if(i-j+1!=k-i+1) break ;
				while(j>=1&&k<=n&&a[j]==a[k]) j--,k++;
				ans=max(ans,k-j-1);
				break ;
			}
			lst=a[j];
			while(k<=n&&cnt[a[j]]<0){
				cnt[a[k]]++;
				err|=(a[k]<a[j]);
				k++;
			}
			err|=(cnt[a[j]]<0);
			if(err) break ;
			ans=max(ans,i-j<<1|1);
			j--;
		}
		for(int t=0;t<=v;t++) cnt[t]=0;
	}
	for(int i=1;i<=n;i++){
		int p=0;
		while(i+1+p<=n&&i-p>=1&&a[i+1+p]==a[i-p]) p++;
		ans=max(ans,p<<1);
		if(i+1+p>n||i-p<1) continue ;
		bool err=0;
		int j=i-p,k=i+p+1,lst=0;
		while(j>=1){
			cnt[a[j]]--;
			for(int t=lst;t<a[j];t++) err|=cnt[t];
			if(err) break ;
			if(a[j]<lst){
				if(i-j+1!=k-i) break ;
				while(j>=1&&k<=n&&a[j]==a[k]) j--,k++;
				ans=max(ans,k-j-1);
				break ;
			}
			lst=a[j];
			while(k<=n&&cnt[a[j]]<0){
				cnt[a[k]]++;
				err|=(a[k]<a[j]);
				k++;
			}
			err|=(cnt[a[j]]<0);
			if(err) break ;
			ans=max(ans,i-j+1<<1);
			j--;
		}
		for(int t=0;t<=v;t++) cnt[t]=0;
	}
	for(int i=1;i<=n;i++){
		int j=i-1,k=i;
		if(j<1) continue ;
		while(k<=n&&a[k]>=a[j]) cnt[a[k++]]++;
		if(k<=n){
			bool err=0;
			int mn=a[k],lst=mn+1;
			cnt[a[k++]]++;
			while(j>=1){
				cnt[a[j]]--;
				for(int t=lst;t<a[j];t++) err|=cnt[t];
				if(err) break ;
				if(a[j]<lst){
					if(k-j+1!=(i-j)*2+cnt[mn]) break ;
					while(k<=n&&a[k]==mn) k++;
					while(j>=1&&k<=n){
						if(a[j]==a[k]) j--,k++;
						else break ;
					}
					ans=max(ans,k-j-1);
					break ;
				}
				lst=a[j];
				while(k<=n&&cnt[a[j]]<0){
					cnt[a[k]]++;
					err|=(a[k]<a[j]&&a[k]!=mn);
					k++;
				}
				err|=(cnt[a[j]]<0);
				if(err) break ;
				// int cc=0;
				// for(int t=k;t<=n;t++){
				// 	if(a[t]<a[j]&&a[t]!=mn) break ;
				// 	cc+=(a[t]==mn);
				// }
				// ans=max(ans,(i-j<<1)+cnt[mn]+cc);
				q[k].push_back({(i-j<<1)+cnt[mn],a[j]});
				j--;
			}
			for(int t=i;t<=n;t++) o[t]=o[t-1]+(a[t]==mn);
			vector<int> stk,w;
			for(int t=n;t>=i;t--){
				if(a[t]!=mn){
					while(stk.size()&&w.back()>=a[t]) stk.pop_back(),w.pop_back();
					stk.push_back(t),w.push_back(a[t]);
				}
				for(auto d:q[t]){
					int p=lower_bound(w.begin(),w.end(),d[1])-w.begin()-1;
					ans=max(ans,d[0]+o[p<0?n:stk[p]-1]-o[t-1]);
				}
				q[t].clear();
			}
		}
		for(int t=0;t<=v;t++) cnt[t]=o[t]=0;
	}
}

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);

	cin>>n>>v;
	for(int i=1;i<=n;i++) cin>>a[i];

	int ans=0;
	Work(ans);
	reverse(a+1,a+n+1);
	for(int i=1;i<=n;i++) a[i]=v-a[i]+1;
	Work(ans);
	for(int i=1;i<=v;i++) ans=max(ans,(int)count(a+1,a+n+1,i));

	cout<<ans<<endl;

	return 0;
}
```
