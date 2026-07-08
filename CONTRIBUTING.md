# Contributing to HYPHEN QA LAB

Thank you for your interest in contributing to HYPHEN QA LAB!

## 🏢 Internal Project Notice

HYPHEN QA LAB is a **proprietary internal project** of HYPHEN CABLE INDUSTRIES PVT. LTD. 
This software is developed exclusively for internal use within the organization.

## 👥 Who Can Contribute?

Contributions are accepted **only from**:
- HYPHEN CABLE INDUSTRIES employees
- Authorized contractors and consultants
- Approved third-party developers under NDA

## 🔒 Confidentiality

All contributors must:
- Sign a Non-Disclosure Agreement (NDA)
- Maintain strict confidentiality
- Not share code or information externally
- Follow company security policies

## 📋 Contribution Process

### 1. Request Access

Contact the project maintainer:
- Email: dev@hyphencable.com
- Subject: "HYPHEN QA LAB - Contribution Request"
- Include: Name, Department, Purpose

### 2. Setup Development Environment

```bash
# Clone repository (internal access required)
git clone https://github.com/hyphen-cable/qa-lab.git

# Install dependencies
npm install

# Setup environment
cp .env.example .env

# Run database migrations
npx drizzle-kit push

# Start development server
npm run dev
```

### 3. Development Guidelines

#### Code Style
- Follow existing code patterns
- Use TypeScript for type safety
- Write clear, descriptive variable names
- Add comments for complex logic
- Follow ESLint rules

#### Naming Conventions
- Components: PascalCase (e.g., `DashboardPage`)
- Files: PascalCase for components, camelCase for utilities
- Variables: camelCase (e.g., `sampleNumber`)
- Constants: UPPER_SNAKE_CASE (e.g., `BIS_STANDARDS`)

#### Component Structure
```typescript
// Imports
import { useState } from 'react';

// Types/Interfaces
interface Props {
  darkMode: boolean;
}

// Component
export function MyComponent({ darkMode }: Props) {
  // State
  const [data, setData] = useState([]);
  
  // Effects
  useEffect(() => {
    // ...
  }, []);
  
  // Handlers
  const handleClick = () => {
    // ...
  };
  
  // Render
  return (
    <div>
      {/* JSX */}
    </div>
  );
}
```

### 4. Testing

Before submitting:
```bash
# Type checking
npm run typecheck

# Build test
npm run build

# Manual testing
npm run dev
```

Test on:
- ✅ Chrome Desktop
- ✅ Chrome Mobile
- ✅ Safari Desktop
- ✅ Safari Mobile (iOS)
- ✅ Firefox Desktop
- ✅ Edge Desktop

### 5. Commit Guidelines

#### Commit Message Format
```
type(scope): subject

body (optional)

footer (optional)
```

#### Types
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting)
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

#### Examples
```bash
# Good commits
git commit -m "feat(calculators): add conductor diameter calculator"
git commit -m "fix(samples): correct date format in sample register"
git commit -m "docs(readme): update installation instructions"

# Bad commits
git commit -m "updated files"
git commit -m "fix bug"
git commit -m "changes"
```

### 6. Pull Request Process

1. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make Changes**
   - Write code
   - Add tests if applicable
   - Update documentation

3. **Commit Changes**
   ```bash
   git add .
   git commit -m "feat(scope): description"
   ```

4. **Push to Repository**
   ```bash
   git push origin feature/your-feature-name
   ```

5. **Create Pull Request**
   - Go to GitHub/GitLab
   - Create PR with clear description
   - Request review from team lead

6. **Code Review**
   - Address review comments
   - Make requested changes
   - Get approval

7. **Merge**
   - Squash and merge
   - Delete feature branch

## 📝 What to Contribute

### Priority Areas

#### High Priority
- Bug fixes
- BIS standard updates
- Calculator accuracy improvements
- Performance optimizations
- Security enhancements

#### Medium Priority
- New features (approved by management)
- UI/UX improvements
- Documentation updates
- Test coverage

#### Low Priority
- Code refactoring
- Style improvements
- Minor enhancements

### Feature Requests

Submit feature requests via:
1. Internal ticketing system
2. Email to project lead
3. Team meetings

Include:
- Feature description
- Business justification
- Expected benefits
- Implementation suggestions

## 🐛 Bug Reports

### How to Report

1. **Check Existing Issues**
   - Search if bug already reported
   - Add details to existing issue if found

2. **Create Detailed Report**
   ```markdown
   **Bug Description**
   Clear description of the bug
   
   **Steps to Reproduce**
   1. Go to '...'
   2. Click on '...'
   3. See error
   
   **Expected Behavior**
   What should happen
   
   **Actual Behavior**
   What actually happens
   
   **Environment**
   - OS: Windows 10
   - Browser: Chrome 120
   - Version: 1.0.0
   
   **Screenshots**
   If applicable
   
   **Additional Context**
   Any other relevant information
   ```

3. **Assign Priority**
   - **Critical**: System down, data loss
   - **High**: Major feature broken
   - **Medium**: Feature partially working
   - **Low**: Minor issue, cosmetic

## 🔧 Development Setup

### Requirements
- Node.js 18+
- npm 9+
- PostgreSQL 14+
- Modern browser
- Git

### Environment Variables
```env
DATABASE_URL=postgresql://user:password@localhost:5432/hyphen_qa_lab
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

### Database Setup
```bash
# Create database
createdb hyphen_qa_lab

# Run migrations
npx drizzle-kit push

# Verify
psql hyphen_qa_lab -c "\dt"
```

## 📚 Resources

### Documentation
- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev)
- [TypeScript Documentation](https://www.typescriptlang.org/docs)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Drizzle ORM Documentation](https://orm.drizzle.team)

### BIS Standards
- IS 694 Part 1
- IS 1554 Part 1
- IS 7098 Part 1

### Company Resources
- Internal Wiki
- Technical Documentation
- Standard Operating Procedures
- Quality Manual

## 🎯 Code of Conduct

### Professional Standards
- Respect colleagues
- Be constructive in feedback
- Maintain professionalism
- Follow company policies
- Protect confidential information

### Quality Standards
- Write clean code
- Test thoroughly
- Document changes
- Follow best practices
- Consider maintainability

## 📞 Contact

### Project Team

**Project Lead**
- Email: project.lead@hyphencable.com
- Phone: +91-XXXX-XXXXXX

**Technical Lead**
- Email: tech.lead@hyphencable.com
- Phone: +91-XXXX-XXXXXX

**QA Manager**
- Email: qa.manager@hyphencable.com
- Phone: +91-XXXX-XXXXXX

### Support

For technical help:
- Email: dev.support@hyphencable.com
- Internal Chat: #hyphen-qa-lab
- Documentation: Company Wiki

## 📅 Release Cycle

- **Major Releases**: Quarterly
- **Minor Releases**: Monthly
- **Patch Releases**: As needed
- **Emergency Fixes**: Immediate

## ✅ Checklist

Before submitting contribution:

- [ ] Code follows project style guidelines
- [ ] All tests pass
- [ ] TypeScript compiles without errors
- [ ] Build completes successfully
- [ ] Documentation updated
- [ ] Commit messages follow convention
- [ ] PR description is clear
- [ ] No sensitive data in code
- [ ] No console.log() in production code
- [ ] Responsive design tested
- [ ] Dark mode works correctly
- [ ] Offline functionality works

## 🙏 Thank You

Thank you for contributing to HYPHEN QA LAB and helping us maintain 
**Quality Beyond Standards**!

---

**HYPHEN CABLE INDUSTRIES PVT. LTD.**

© 2026 All Rights Reserved
