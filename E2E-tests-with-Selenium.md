# Selenium E2E Testing Framework

## Overview

This project includes a comprehensive end-to-end testing framework built with Selenium WebDriver, designed to validate user workflows and ensure application functionality across different browsers and configurations.


### Configuration Options

The framework supports multiple execution modes:

- **Browser Selection**: Chrome and Firefox support
- **Headless Mode**: Background execution for CI/CD
- **Visible Mode**: Interactive debugging and development
- **Screenshot Capture**: Automatic test artifact generation

## Test Scenarios

### Tansel's User Journey

The primary test scenario follows Tansel, a Turkish user with accessibility needs, through a complete application workflow:

1. **Language Localization**: Interface switching to Turkish
2. **Authentication**: User login with credentials
3. **Accessibility**: Dark theme activation for visual comfort
4. **Navigation**: Moving between application sections
5. **Garden Management**: Creating and configuring gardens
6. **Community Interaction**: Forum participation
7. **Task Coordination**: Creating and managing tasks
8. **Verification**: End-to-end workflow validation

### Internationalization Testing

The framework includes comprehensive i18n testing capabilities:

- Dynamic text detection for multiple languages
- UI element identification across locales
- Form validation in different languages
- Cultural adaptation verification

## Technical Features

### Advanced UI Interaction

- **Modal Management**: Automated handling of overlay components
- **Dynamic Element Detection**: Text-based element location
- **JavaScript Integration**: Direct DOM manipulation when needed
- **Animation Handling**: Proper timing for UI transitions

### Cross-Browser Compatibility

The framework ensures consistent behavior across:
- Google Chrome (latest)
- Mozilla Firefox (latest)
- Headless execution environments

### Accessibility Testing

Special focus on accessibility features:
- Dark theme functionality
- Screen reader compatibility
- Keyboard navigation
- Small screen adaptations (1366x768)

## Running Tests

### Prerequisites

```bash
cd e2e-tests
npm install

# Run all tests
npm run test

# Browser-specific execution
npm run test:chrome
npm run test:firefox

# Headless execution
npm run test:headless

# Tansel scenario
npm run test:tansel

# Visible Chrome execution
HEADLESS=false npm run test:tansel
```

## Environment Variables

| Variable   | Values                     | Default                    |
|------------|-----------------------------|----------------------------|
| `BROWSER`  | `chrome` \| `firefox`       | `chrome`                   |
| `HEADLESS` | `true` \| `false`           | `true`                     |
| `BASE_URL` | Any valid application URL   | `http://localhost:5173/`   |

---

## Test Data Management

### User Credentials

\`\`\`javascript
const testData = {
  user: {
    username: 'tanselarabaci',
    password: 'TanselGarden123!'
  }
}
\`\`\`

---

## Test Artifacts

- Screenshots automatically saved to the \`screenshots/\` directory  
- Timestamped execution logs  
- Browser console output capture  

---

## Development Guidelines

### Adding New Tests

- Create page objects for new UI components  
- Extend \`BasePage\` for shared functionality  
- Use descriptive test names and structured logging  
- Include screenshot capture for verification  

### Best Practices

- Prefer **explicit waits** over arbitrary delays  
- Use robust, text-aware element selectors  
- Handle dynamic/animated UI components correctly  
- Keep test data in separate files  

---

## Debugging

The framework includes multiple debugging tools:

- Step-by-step execution logs  
- Automatic screenshots at key steps  
- Browser console monitoring  
- DOM inspection helpers  

---

## Integration

### CI/CD Pipeline

- Fully supports headless execution  
- Proper exit codes for pipeline status  
- Build-artifact generation  
- Parallel test execution  

### Reporting

- Summary of all test runs  
- Screenshot galleries  
- Performance metrics  
- Detailed error diagnostics  

---

## Dependencies

- \`selenium-webdriver\` ^4.15.0  
- \`mocha\` ^10.2.0  
- \`chai\` ^4.3.10  

---

## Browser Requirements

- Chrome **90+** or Firefox **88+**  
- WebDriver binaries (auto-managed)  
- Display server required for non-headless mode  
