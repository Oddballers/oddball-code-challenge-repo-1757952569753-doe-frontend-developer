# oddball-code-challenge-repo-1757952569753-doe-frontend-developer

# Coding Challenge

## Problem Description
Hi John, this coding challenge is designed for the Frontend Developer position you are applying for. It is set at an intermediate level, allowing you to showcase your skills in React, TypeScript, and modern CSS practices.

## Requirements
- Build a responsive web application that displays a list of users.
- Each user should have a name, email, and a button to view more details.
- Implement state management using Redux to handle the user list.
- Include a testing strategy using Jest to ensure the application is functioning correctly.
- Style the application using CSS/SCSS for a polished look.

## Technical Specifications  
- Use React and TypeScript.
- Utilize Redux for state management.
- Implement at least two unit tests with Jest.
- The application should be responsive and work on mobile and desktop screens.
- Use Git for version control.

## Starter Files

### File 1: `App.tsx`
```typescript
import React from 'react';
import { Provider } from 'react-redux';
import { createStore } from 'redux';
import UserList from './UserList';
import rootReducer from './reducers';

const store = createStore(rootReducer);

const App: React.FC = () => {
  return (
    <Provider store={store}>
      <div className="App">
        <h1>User List</h1>
        <UserList />
      </div>
    </Provider>
  );
};

export default App;
```

### File 2: `UserList.tsx`  
```typescript
import React, { useEffect } from 'react';
import { useDispatch, useSelector } from 'react-redux';
import { fetchUsers } from './actions';
import { RootState } from './reducers';

const UserList: React.FC = () => {
  const dispatch = useDispatch();
  const users = useSelector((state: RootState) => state.users);

  useEffect(() => {
    dispatch(fetchUsers());
  }, [dispatch]);

  return (
    <div className="user-list">
      {users.map(user => (
        <div key={user.id} className="user-item">
          <h2>{user.name}</h2>
          <p>{user.email}</p>
          <button>View Details</button>
        </div>
      ))}
    </div>
  );
};

export default UserList;
```

### File 3: `actions.ts`
```typescript
import { User } from './types';

export const FETCH_USERS = 'FETCH_USERS';

export const fetchUsers = () => {
  return async (dispatch: any) => {
    const response = await fetch('https://jsonplaceholder.typicode.com/users');
    const data: User[] = await response.json();
    dispatch({ type: FETCH_USERS, payload: data });
  };
};
```

## Sample Data
No specific sample data is required, as the application fetches data from an external API.

## Evaluation Criteria
- Correctness of the implementation.
- Adherence to responsive design principles.
- Quality and coverage of tests written using Jest.
- Code readability and maintainability.
- Proper use of TypeScript and Redux.

## Submission Instructions
Please submit your completed code in a zipped folder, including all relevant files. Ensure that your code is well-commented and follows best practices. Include your tests and any additional information in a README file.