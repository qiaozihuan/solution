### 题意：
题目是说给定 $n$ 个字符串 $s$ 和 $1$ 个字符串 $U$，要求将所有字符串 $s$ 至多分成 $2$ 个部分，使得每部分前面一个是后面一个的子序列，且所有都是 $U$ 的子序列。求一组构造。

### 题目分析：
首先我们不难想到的一种贪心是先按长度从大到小排序，维护两个部分，能放就放。但我们会发现这样直接做的话，可能有些两个都能放的字符串随便放在了一个里面，后面的又只能放在这个里面但又不能放在这个两个都能放的串后面，就会导致多判无解。

我们可以想到这些两个都能放的既然现在无法确定放在哪里，我们就先将它存起来。我们贪心的想这些长度更长的串肯定是比长度更短的串放在更前面的，且一定会占用一个位置，我们让越多的串一同占用这个位置，其它串放不了的可能性就越小。那么我们每轮，先判该串若两边都不能接就直接无解，否则我们能加到这个存起来的位置就加，等后面没有能接上这个存起来的串的时候再放，就可以决策了。
### 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=5e3+10;
inline int read(){
	int w=0,f=1;
	char ch=getchar();
	while(ch<'0' || '9'<ch){
		if(ch=='-') f=-1;
		ch=getchar();
	}
	while('0'<=ch && ch<='9'){
		w=(w<<3)+(w<<1)+(ch^48);
		ch=getchar();
	}
	return w*f;
}
inline void write(int x){
	if(x<0){
		putchar('-');
		x=-x;
	}
	if(x>=10) write(x/10);
	putchar('0'+x%10);
}
string s[N],U;
int n,len[N];
bool vis[N][N];
inline bool check(string a,string b){//a是b的子序列 
	if(a.size()>b.size()) return false;
	int pos=0;
	for(int i=0;i<(int)b.size();i++){
		if(b[i]==a[pos]){
			pos++;
			if(pos==(int)a.size()) return true;
		}
	}
	return false;
}
inline bool cmp(string a,string b){
    return a.size()>b.size();
}
inline bool cmp1(string a,string b){
	return a.size()<b.size();
}
vector<string> ans1,ans2,ans3;
signed main(){
	cin.tie(0);cout.tie(0);
	// freopen("evolve.in","r",stdin);
	// freopen("evolve.out","w",stdout);
	n=read();
	cin>>U;
	int maxlen=0;
	for(int i=1;i<=n;i++) cin>>s[i];
    sort(s+1,s+1+n,cmp);
    ans1.push_back(U);
    ans2.push_back(U);
    for(int i=1;i<=n;i++){
        bool f1=check(s[i],ans1.back()),f2=check(s[i],ans2.back());
        if(f1+f2==0){
            cout<<"impossible";
            return 0;
        }
        if(ans3.empty()){
            if(f1^f2){
                (f1?ans1:ans2).push_back(s[i]);
                continue;
            }
            ans3.push_back(s[i]);
        } else{
            if(check(s[i],ans3.back())) ans3.push_back(s[i]);
            else{
                for(auto now:ans3) (f2?ans1:ans2).push_back(now);
                (f2?ans2:ans1).push_back(s[i]);
                ans3.clear();
            }
        }
    }
    for(auto now:ans3) (check(now,ans1.back())?ans1:ans2).push_back(now);
	write(ans1.size()-1);
	putchar(' ');write(ans2.size()-1);
	putchar('\n');
	sort(ans1.begin(),ans1.end(),cmp1);sort(ans2.begin(),ans2.end(),cmp1);
    bool f=1;
	for(auto now:ans1){
        if(f && now==U){
            f=0;
            continue;
        }
        cout<<now<<'\n';
    } 
    f=1;
	for(auto now:ans2){
        if(f && now==U){
            f=0;
            continue;
        }
        cout<<now<<'\n';
    } 
	return 0;
} 
```
