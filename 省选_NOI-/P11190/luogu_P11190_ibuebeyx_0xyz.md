注意到非回文串最短 $2$ 个字母，所以答案最大为 $\lfloor\frac{n}{2}\rfloor$。分类讨论，假设 $s$ 中出现次数最多的字母是 $x$，它出现了 $c_x$ 次。
- 如果 $c_x\le\frac{n}{2}$，那么答案就是 $\lfloor\frac{n}{2}\rfloor$，我们每次选择剩下字母中出现次数最多的 $2$ 个字母，然后将它们设置为一个新的非回文串。如果 $n$ 是奇数，最后的非回文串会有 $3$ 个不同的字母。
- 如果 $c_x>\frac{n}{2}$，不难发现答案最多为 $h=n-c_x$，这是因为只有字母 $x$ 的串必定回文。具体的构造需要为每个非 $x$ 的字符搭配一些 $x$。我的构造方法是为前 $h-1$ 个串均是一个 $x$ 搭配一个非 $x$ 字母，第 $h$ 个串是最后一个非 $x$ 字母搭配剩余 $c_x-h+1$ 个 $x$。此时前 $h-1$ 个串绝对不回文，检验最后一个串是否回文即可知道是否有解。当然这样有反例，所以我们可以 `random_shuffle` $x$ 的顺序，如果构造 $9$ 次，最后一个串都回文，那就无解；否则输出这 $h$ 个串即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int _=1e5+5;
int C,T,fl,n,a[26],c,op;
vector<int>b[26],d[26],f[_];
char s[_];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>C>>T;
	while(T--){
		cin>>n>>(s+1);fl=-1;op=0;
		for(int i=0;i<26;i++)a[i]=0,b[i].clear();
		for(int i=1;i<=n;i++)a[s[i]-'a']++,b[s[i]-'a'].push_back(i);
		for(int i=0;i<26;i++)
			if(a[i]*2>n)fl=i;
		if(~fl){
			for(int u=0;u<9;u++){
				c=0;
				for(int i=1;i<=n;i++)f[i].clear();
				for(int i=0;i<26;i++)d[i]=b[i],random_shuffle(d[i].begin(),d[i].end());
				for(int i=1;i<=n;i++)
					if(s[i]-'a'!=fl)f[++c].push_back(d[fl].back()),d[fl].pop_back(),f[c].push_back(i);
				while(d[fl].size())f[c].push_back(d[fl].back()),d[fl].pop_back();
				for(int i=1;i<=c;i++)sort(f[i].begin(),f[i].end());
				for(int i=0;i<f[c].size();i++)
					if(s[f[c][i]]!=s[f[c][f[c].size()-1-i]])op=1;
				if(op)break;
			}
			if(!op||!c)cout<<"Shuiniao\n";
			else{
				cout<<"Huoyu\n"<<c<<'\n';
				for(int i=1;i<=c;i++){
					cout<<f[i].size()<<' ';
					for(auto j:f[i])cout<<j<<' ';
					cout<<'\n';
				}
			}
		}else{
			cout<<"Huoyu\n"<<n/2<<'\n';
			for(int i=1;i<=n/2;i++){
				int mx=-1,sm=-1;
				for(int j=0;j<26;j++)
					if(a[j]>a[mx]||mx==-1)sm=mx,mx=j;
					else if(a[j]>a[sm]||sm==-1)sm=j;
				a[sm]--;a[mx]--;
				vector<int>e;
				e.push_back(b[mx].back());b[mx].pop_back();
				e.push_back(b[sm].back());b[sm].pop_back();
				if(n-i*2==1)
					for(int j=0;j<26;j++)
						if(a[j])e.push_back(b[j].back()),a[j]--;
				sort(e.begin(),e.end());
				cout<<e.size()<<' ';
				for(auto j:e)cout<<j<<' ';
				cout<<'\n';
			}
		}
	}
	return 0;
}
```
