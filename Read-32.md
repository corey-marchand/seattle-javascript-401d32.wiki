# Custom Hooks: Socket 

## Building your Own Hooks 
   * Hooks are a new addition in React 16.8. They let you use 
     state and other React features without writing a class.

## Extracting a Custom Hook
   * When we want to share logic between two JavaScript 
     functions, we extract it to a third function. Both 
     components and Hooks are functions, so this works for them 
     too!
   * Ex: 

```
import React, { useState, useEffect } from 'react';

function useFriendStatus(friendID) {
  const [isOnline, setIsOnline] = useState(null);

  useEffect(() => {
    function handleStatusChange(status) {
      setIsOnline(status.isOnline);
    }

    ChatAPI.subscribeToFriendStatus(friendID, handleStatusChange);
    return () => {
      ChatAPI.unsubscribeFromFriendStatus(friendID, handleStatusChange);
    };
  });

  return isOnline;
}
```

## The Benefits of Using Hooks
   * Hooks have a lot of benefit to us as developers, and they 
     are going to change the way we write components for the 
     better. They already help us to write clearer and more 
     concise code - it's like we went on a code diet and we lost 
     a lot of weight and we look better and feel better. It 
     brings out our jawline and makes us feel lighter on our 
     toes. It's the one change that works for us. Just look at 
     what React Hooks have done for others!