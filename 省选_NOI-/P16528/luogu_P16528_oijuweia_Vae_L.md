有会这个题之后不笑的吗，那你们也太能绷了。

01trie 之类的状物明显过不去，于是你会考虑性质去优化他。

欸那是不是如果前面有数和我异或上之后高于 $m$ 的位全没了就好了。

然后你发现很明显这是对的。

于是直接将当前数右移 $x$ 位，这里的 $x$ 为  $m$ 的最高位，检查前面是否有一样的或者只有 $x$ 位不一样，对于后者，记录下下标然后直接异或 check 即可，前者当然合法。

代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,a[5000005],mp[5000005*20];
signed main()
{
	ios::sync_with_stdio(false);cin.tie(nullptr);
	cin>>n>>m;
	for(int i=1;i<=n;i++) cin>>a[i];
	int ma=__lg(m),last=1;
	for(int i=1;i<=n;i++)
	{
		int w=mp[(a[i]>>ma)^1];
		if(mp[a[i]>>ma]) 
		{
			for(int j=last;j<i;j++) mp[a[j]>>ma]=0;
			last=i;
			cout<<"Y";
		}
		else if(w&&(a[i]^a[w])<m)
		{
			for(int j=last;j<i;j++) mp[a[j]>>ma]=0;
			last=i;
			cout<<"Y";			
		}
		else mp[a[i]>>ma]=i,cout<<"N"; 
	}
	return 0;
}
