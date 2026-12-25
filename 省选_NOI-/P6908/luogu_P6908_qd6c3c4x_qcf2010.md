# 思路

初看这道题没什么思路，那就干脆按最蠢的方法做：把给定的字符串从短到长排个序（因为一个字符串不可能是比它短的字符串的子序列），然后准备两个序列 $s_1$ 和 $s_2$，对于每一个字符串，尝试放入其中一个。一个字符串若能放入一个序列，要么这个序列为空，要么序列尾部的字符串是这个字符串的子序列。

但这样有一个很显然的问题：若当前的字符串既能放入 $s_1$ 又能放入 $s_2$ 怎么办呢？随便放入其中一个？不行，可能会导致有解判成无解。我们可以再准备一个临时序列 $s_3$，尝试将其放入 $s_3$，表示这个字符串待定。

可这样又有一个问题：如果连 $s_3$ 都放入不了怎么办？仔细思考发现，此时 $s_3$ 这个整体放入 $s_1$ 和 $s_2$ 任意一个序列是可行的，当前字符串也一样，因此我们令当前字符串放入 $s_1$，$s_3$ 放入 $s_2$ ，然后清空 $s_3$ 即可。

回到前面，当前字符串若只能放入 $s_1$ 或 $s_2$，直接放入可行的序列，并把 $s_3$ 放入另一个序列然后清空（因为此时已经知道了这些待定字符串必须放在哪里）；若 $s_1$ 和 $s_2$ 都无法放入，此时便是无解了。

最后令 $s_3$ 放入 $s_1$，检查 $s_1$ 和 $s_2$ 尾部的字符串是否均为给定字符串的子序列即可。

感觉很简单但是过于巧妙想不到？

# 代码

:::success[AC]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=4010;

int n;
string s[N];

bool IsSubSeq(const string& x,const string& y){
    int pos=0,len=y.size();
    for(auto& c:x){
        while(pos<len&&c!=y[pos]) ++pos;
        if(pos==len) return 0;
        ++pos;
    }
    return 1;
}

bool Cmp(const string& x,const string& y){
    return x.size()<y.size();
}

void Solve(){
    for(int i=1;i<=n;++i){
        if(!IsSubSeq(s[i],s[0])){
            cout<<"impossible\n";
            return;
        }
    }
    sort(s+1,s+n+1,Cmp);
    vector<int> a,b,c;
    for(int i=1;i<=n;++i){
        bool f1=(a.empty()||IsSubSeq(s[a.back()],s[i])),f2=(b.empty()||IsSubSeq(s[b.back()],s[i]));
        if(f1&&f2){
            if(c.empty()||IsSubSeq(s[c.back()],s[i])) c.push_back(i);
            else{
                a.push_back(i);
                for(auto& id:c) b.push_back(id);
                c.clear();
            }
        }else if(f1){
            a.push_back(i);
            for(auto& id:c) b.push_back(id);
            c.clear();
        }else if(f2){
            b.push_back(i);
            for(auto& id:c) a.push_back(id);
            c.clear();
        }else{
            cout<<"impossible\n";
            return;
        }
    }
    for(auto& id:c) b.push_back(id);
    if((a.empty()||IsSubSeq(s[a.back()],s[0]))&&(b.empty()||IsSubSeq(s[b.back()],s[0]))){
        cout<<a.size()<<" "<<b.size()<<"\n";
        for(auto& id:a) cout<<s[id]<<"\n";
        for(auto& id:b) cout<<s[id]<<"\n";
    }else{
        cout<<"impossible\n";
        return;
    }
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	
	cin>>n>>s[0];
	for(int i=1;i<=n;++i) cin>>s[i];
	
	Solve();

	return 0;
}

```
:::
