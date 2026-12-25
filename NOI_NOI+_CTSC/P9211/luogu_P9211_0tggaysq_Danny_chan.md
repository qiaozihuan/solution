一开始在想动态规划，想了半天没做出来。后来充分发挥人类的智慧，也就是随机化就水过了。

思路大概是随机化每一段其中的一个位置然后看和下一段是否匹配。选的越多距离正确就越近，我就取 $500$ 次了。

我们来分析一下随机化的正确性，因为 $n\le 3\times 10^3,m\le 3\times 10^5$ 所以修改量极低为 $0.01$ 还有我们易算出 $x$ 和 $x+L$ 在 $S_{real}$ 中相同概率差不多为 $0.98$ 根据这些数据我们易得取 $500$ 次正确概率还是极高的。

~~如果错了那是真非酋。~~

最后枚举每一段对应的位置，取每个对应位置上字母出现次数最多的就是最优解。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
int l1,l2,n,m;
string s; 
int f[210],k,maxx=-1e9;
int main(){
	ios::sync_with_stdio(0);
	cin.tie();
	cout.tie();
	srand(time(0));
	cin>>l1>>l2>>n>>m;
	cin>>s;
	s=" "+s;
	for(int i=1;i<=l2;i++){
		int sum=0;
		for(int j=1;j<=500;j++){//随机化位置 
			int x=rand()%(l1-i)+1;
			if(s[x]==s[x+i]){
				sum++;
			} 
		}
		if(sum>maxx){
			maxx=sum;
			k=i;
		}
	}
	cout<<k<<endl;
	for(int i=1;i<=k;i++){
		memset(f,0,sizeof(f));
		maxx=-1e9;
		char x;
		for(int j=i;j<=l1;j+=k){
			f[s[j]]++;
			if(f[s[j]]>maxx){//选出现次数最多的 
				maxx=f[s[j]];
				x=s[j];
			}
		}
		cout<<x; 
	}
	return 0;
}
```
