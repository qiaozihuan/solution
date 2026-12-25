**提示：本题解是对已有题解的补充说明。**

---

题目限制是不能有长度大于 $2$ 的连续段，那么长度为 $1$ 和 $2$ 的连续段是可用的。我们想到一个朴素的想法：用长 $1$ 的一段表示 $\texttt 0$，用长 $2$ 的一段表示 $\texttt 1$。此时**期望**的长度达到了题目要求的 $\left \lfloor \frac32n \right \rfloor$，也容易解码，但是很容易卡掉。

我们也可以考虑用长 $1$ 的一段表示 $\texttt 1$，用长 $2$ 的一段表示 $\texttt 0$，显然也不能通过。但这给了我们启发：我们可以根据给出的字符串动态地将长为 $1$ 和 $2$ 的两类连续段分配为 $\texttt 0$ 或 $\texttt 1$ 的表示。

接下来我们要考虑一下方案的可行性。假设原串中较多的一类字符有 $a$ 个，较少的有 $b$ 个，那么我们最少需要 $a+2b$ 的字符来表示原串。发现 $a+b=n$，同时由于 $b \le a$，我们可以得到 $b$ 的上界为 $b \le \lfloor \frac n2 \rfloor$。所以最少可用来表示原串的字符数最多为 $a+2b=n+b\le n+\lfloor \frac n2 \rfloor=\left \lfloor \frac32n \right \rfloor$。它刚好符合了题目要求，所以方案是可行的！

但解码又有问题：较多的一类字符是 $\texttt 0$ 还是 $\texttt 1$ 呢？我们发现满足我们方案的原串的表示法有两种，一种是以 $\texttt 1$ 开头的一种，而另一种以 $\texttt 0$ 开头，又携带了 $1 \operatorname{bit}$ 的信息，恰好表示较多一类字符。

于是我们的方案大功告成了！

```cpp
#include <iostream>
#include <algorithm>
#include <cmath>
#include <vector>
using namespace std;

string send(int n,string P)
{
    int cnt[2] = {0,0};
    for(int i = 0;i < n;i++)
    {
        cnt[P[i] - 48]++;
    }
    string Q;
    if(cnt[0] < cnt[1])
    {
        int p = 0;
        for(int i = 0;i < n;i++)
        {
            if(P[i] == '0') Q.push_back('0' + p),Q.push_back('0' + p);
            else Q.push_back('0' + p);
            p ^= 1;
        }
    }
    else
    {
        int p = 1;
        for(int i = 0;i < n;i++)
        {
            if(P[i] == '1') Q.push_back('0' + p),Q.push_back('0' + p);
            else Q.push_back('0' + p);
            p ^= 1;
        }
    }
    return Q;
}

string receive(int m,string Q)
{
    char l = Q[0];
    char s = 97 - Q[0];
    string P;
    for(int i = 0;i < m;)
    {
        if(i == m) P.push_back(s),i++;
        else if(Q[i] == Q[i + 1]) P.push_back(l),i += 2;
        else P.push_back(s),i++;
    }
    return P;
}

int main()
{
	int T,r;
    cin >> T >> r;
    while(T--)
    {
        if(r == 1)
        {
            int n;
            string P;
            cin >> n >> P;
            string Q = send(n,P);
            cout << Q.size() << endl << Q << endl;
        }
        if(r == 2)
        {
            int m;
            string Q;
            cin >> m >> Q;
            string P = receive(m,Q);
            cout << P.size() << endl << P << endl;
        }
    }
	return 0;
} 
```
