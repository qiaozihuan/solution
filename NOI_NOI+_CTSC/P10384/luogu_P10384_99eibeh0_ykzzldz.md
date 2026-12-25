对于有 $\texttt {aa}$ 的部分，我们先找到一个 $\texttt {aa}$，用这个 $\texttt {aa}$ 与其他表现为 $\texttt {A}$ 的杂交，当与一个 $\texttt {Aa}$ 杂交，次数为 $k$ 时，有一次表现为 $\texttt {a}$ 的概率为 $\frac{1}{2^k}$，此时，我们若对于每个进行 $22$ 次杂交，出错的概率是极低的。

先给出这部分的代码，期望 $20$ 分，实际 $25$ 分：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e4+10;
char query(int k);
void cross(int i, int j);
vector<string> guess(int n){
	vector<string>ans;
	char c[N];
	int jl=0,cnt=n;
	for(int i=1;i<=n;i++){
		c[i]=query(i);
		if(c[i]=='a')jl=i;
	}
	for(int i=1;i<=n;i++){
		if(c[i]=='a'){
			ans.push_back("aa");
			continue;
		}
		int f=0;
		for(int j=1;j<=22;j++){
			cnt++;
			cross(i,jl);
			if(query(cnt)=='a'){
				f=1;
				ans.push_back("Aa");
				break;
			}
		}
		if(!f)ans.push_back("AA");
	}
	return ans;
}
```
然后我们沿着部分分思考：在只有 $\texttt {AA}$ 和 $\texttt {Aa}$ 时，如何构造出一个 $\texttt {aa}$？

要构造出 $\texttt {aa}$，我们取两个基因型 $x,y$，先将它们杂交，得到 $z$，随后，将 $x$ 与 $z$、$y$ 与 $z$ 分别杂交，以此类推，当操作次数较多且 $x$ 与 $y$ 中有 $\texttt {a}$ 时，得到 $\texttt {aa}$ 的概率是比较高的，具体来说，经过实测，这一部分取操作次数为 $14$ 可以通过。下面给出代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e4+10;
char query(int k);
void cross(int i, int j);
vector<string> guess(int n){
	vector<string>ans;
	char c[N];
	int jl=0,cnt=n;
	for(int i=1;i<=n;i++){
		c[i]=query(i);
		if(c[i]=='a')jl=i;
	}
	if(jl){
		for(int i=1;i<=n;i++){
			if(c[i]=='a'){
				ans.push_back("aa");
				continue;
			}
			int f=0;
			for(int j=1;j<=22;j++){
				cnt++;
				cross(i,jl);
				if(query(cnt)=='a'){
					f=1;
					ans.push_back("Aa");
					break;
				}
			}
			if(!f)ans.push_back("AA");
		}
	}
	else{
		for(int i=1;i<=n;i+=2){
			for(int j=1;j<=14;j++){
				cross(i,i+1);
				cnt++;
				if(query(cnt)=='a'){
					jl=cnt;
					break;
				}
				cross(i,cnt);
				cnt++;
				if(query(cnt)=='a'){
					jl=cnt;
					break;
				}
				cross(i+1,cnt-1);
				cnt++;
				if(query(cnt)=='a'){
					jl=cnt;
					break;
				}
			}
			if(jl)break;
			ans.push_back("AA");
			ans.push_back("AA");
		}
		for(int i=ans.size()+1;i<=n;i++){
			if(c[i]=='a'){
				ans.push_back("aa");
				continue;
			}
			int f=0;
			for(int j=1;j<=20;j++){
				cnt++;
				cross(i,jl);
				if(query(cnt)=='a'){
					f=1;
					ans.push_back("Aa");
					break;
				}
			}
			if(!f)ans.push_back("AA");
		}
	}
	return ans;
}
```
