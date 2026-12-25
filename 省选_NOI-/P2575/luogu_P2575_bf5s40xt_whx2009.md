## 本题思路：
我们可以把每一层看做一个独立的游戏，因为本题的列数不是很多，我们就可以用 $2^{20}$ 来枚举每一次棋子摆放的状态，然后每一个状态的 SG 函数是很好求的，直接枚举移动的棋子，然后取 mex 就可以了。

针对多行，我们直接给每一行的答案做 Nim 游戏就完成了。
## 本题代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
int sg[(1<<20)];
vector<int>s[(1<<20)];
signed main(){
	for(int i=(1<<20)-1;i>=0;i--){
		if(s[i].size()==0) sg[i]=0;
		else{
			int l=0;sort(s[i].begin(),s[i].end());
			for(int j=0;j<s[i].size();j++){
				if(s[i][j]==l) l++;
				if(s[i][j]>l) break;
			}
			sg[i]=l;
		}s[i].clear();
		int op=-1;
		for(int j=0;j<20;j++){
			if(!(i&(1<<j))) op=j;
			else{
				if(op==-1) continue;
				s[((i^(1<<j))^(1<<op))].push_back(sg[i]);
			}
		}
	}
	int t;cin>>t;
	while(t--){
		int sum=0,n;cin>>n;
		for(int i=1;i<=n;i++){
			int num=0,m;cin>>m;
			for(int j=1;j<=m;j++){
				int x;cin>>x;
				num=num+(1<<(x-1));
			}
			sum^=sg[num];
		}
		if(sum) cout<<"YES"<<'\n';
		else cout<<"NO"<<'\n';
	}
	return 0;
}
```
