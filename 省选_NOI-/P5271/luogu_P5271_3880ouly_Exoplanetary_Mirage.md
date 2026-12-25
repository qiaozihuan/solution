考虑把 $p^{k}$ 个数分成 $p$ 组，每组 $p^{k-1}$ 个数。我们将每组分治下去，这样我们就只用考虑组之间的连边。

对于前 $p-1$ 组，我们对每组的每个元素选定一个下组的元素作为出边，我们对着每个元素一直沿出边走能走出一个 $p$ 元组，然后我们对于每个元素，将出边变成下一个元素。将上述过程执行 $p^{k-1}$ 即可得出所有组别之间的连边。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=2e3+5;
int p,k;
int n=1;

void calc(vector<int> &v){
	if(v.size()==1) return;
	vector<vector<int>> zu,nxt;
	zu.resize(p+5);nxt.resize(p+5);
	int sz=v.size();
	for(int i=p;i>=1;i--){
		for(int j=0;j<sz/p;j++){
			zu[i].push_back(v.back());
			v.pop_back();
		}
		nxt[i].resize(sz/p+5);
	}
	v.shrink_to_fit();
	for(int i=1;i<=p;i++){
		for(int j=0;j<sz/p;j++){
			nxt[i][j]=j-1;
		}
	}
	for(int i=1;i<=sz/p;i++){
		for(int j=0;j<sz/p;j++){
			int jj=j;
			for(int k=1;k<=p;k++){
				cout<<zu[k][jj]<<' ';
				nxt[k][jj]++;
				if(nxt[k][jj]==sz/p) nxt[k][jj]=0;
				jj=nxt[k][jj];
			}
			cout<<'\n';
		}
	}
	nxt.clear();nxt.shrink_to_fit();
	for(int i=1;i<=p;i++) calc(zu[i]);
	zu.clear();zu.shrink_to_fit();
}

signed main(){
	ios::sync_with_stdio(0);cin.tie(0);
	cin>>p>>k;
	for(int i=1;i<=k;i++) n*=p;
	cout<<"YES"<<endl;
	vector<int> vec;
	for(int i=0;i<n;i++) vec.push_back(i);
	calc(vec);
	return 0;
}
```
